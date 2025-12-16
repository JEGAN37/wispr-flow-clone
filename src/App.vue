<script setup lang="ts">
import { ref } from "vue";

let socket: WebSocket | null = null;
let audioContext: AudioContext | null = null;
let processor: ScriptProcessorNode | null = null;
let source: MediaStreamAudioSourceNode | null = null;

const recording = ref(false);
const transcript = ref("");

async function startRecording() {
  transcript.value = "";

  const stream = await navigator.mediaDevices.getUserMedia({ audio: true });

  socket = new WebSocket(
    "wss://api.deepgram.com/v1/listen?punctuate=true&encoding=linear16&sample_rate=16000",
    ["token", import.meta.env.VITE_DEEPGRAM_KEY]
  );

  socket.onmessage = (msg) => {
    const data = JSON.parse(msg.data);
    const text = data.channel?.alternatives?.[0]?.transcript;
    if (text) transcript.value += text + " ";
  };

  audioContext = new AudioContext({ sampleRate: 16000 });
  await audioContext.resume();

  source = audioContext.createMediaStreamSource(stream);
  processor = audioContext.createScriptProcessor(4096, 1, 1);

  source.connect(processor);
  processor.connect(audioContext.destination);

  processor.onaudioprocess = (e) => {
    if (!socket || socket.readyState !== WebSocket.OPEN) return;

    const input = e.inputBuffer.getChannelData(0);
    const buffer = new ArrayBuffer(input.length * 2);
    const view = new DataView(buffer);

    let offset = 0;
    for (let i = 0; i < input.length; i++, offset += 2) {
      let s = Math.max(-1, Math.min(1, input[i]));
      view.setInt16(offset, s < 0 ? s * 0x8000 : s * 0x7fff, true);
    }

    socket.send(buffer);
  };

  recording.value = true;
}

function stopRecording() {
  recording.value = false;
  processor?.disconnect();
  source?.disconnect();
  audioContext?.close();
  socket?.close();
}
</script>

<template>
  <div class="bg">
    <!-- Floating Orbs -->
    <div class="orb orb1"></div>
    <div class="orb orb2"></div>
    <div class="orb orb3"></div>

    <!-- Main Card -->
    <div class="card">
      <h1>Wispr Flow</h1>
      <p class="tagline">Push-to-talk voice to text</p>

      <button
        class="mic-btn"
        :class="{ recording }"
        @mousedown="startRecording"
        @mouseup="stopRecording"
        @mouseleave="stopRecording"
      >
        {{ recording ? "Listening…" : "🎙 Hold to Talk" }}
      </button>

      <div class="wave" v-if="recording">
        <span v-for="n in 5" :key="n"></span>
      </div>

      <div class="output">
        <textarea
          readonly
          placeholder="Your transcribed text will appear here..."
          :value="transcript"
        ></textarea>
        <span v-if="recording" class="caret">▍</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* ===== Background ===== */
.bg {
  position: fixed;
  inset: 0;
  background: #0b0b0f;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* ===== Floating Orbs ===== */
.orb {
  position: absolute;
  width: 420px;
  height: 420px;
  border-radius: 50%;
  filter: blur(120px);
  opacity: 0.6;
  animation: float 20s infinite ease-in-out;
}

.orb1 {
  background: #ffb703;
  top: -120px;
  left: -120px;
}

.orb2 {
  background: #fb7185;
  bottom: -140px;
  right: -120px;
  animation-delay: -6s;
}

.orb3 {
  background: #818cf8;
  top: 40%;
  left: 55%;
  animation-delay: -12s;
}

@keyframes float {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(40px, -60px); }
}

/* ===== Card ===== */
.card {
  width: 720px;
  padding: 36px;
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.78);
  backdrop-filter: blur(18px);
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.55);
  text-align: center;
  z-index: 1;
}

/* ===== Text ===== */
h1 {
  font-size: 34px;
  font-weight: 600;
  letter-spacing: 0.3px;
  background: linear-gradient(90deg, #fb7185, #818cf8);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.tagline {
  font-size: 14px;
  font-weight: 500;
  color: #111;
  margin-bottom: 28px;
}

/* ===== Button ===== */
.mic-btn {
  width: 210px;
  height: 58px;
  border-radius: 999px;
  border: none;
  cursor: pointer;
  font-size: 16px;
  font-weight: 500;
  background: linear-gradient(135deg, #fb7185, #818cf8);
  color: white;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
  transition: all 0.25s ease;
}

.mic-btn:hover {
  transform: scale(1.03);
}

.mic-btn.recording {
  animation: glow 1.4s infinite;
}

@keyframes glow {
  0% { box-shadow: 0 0 0 0 rgba(129, 140, 248, 0.6); }
  70% { box-shadow: 0 0 0 16px rgba(129, 140, 248, 0); }
  100% { box-shadow: 0 0 0 0 rgba(129, 140, 248, 0); }
}

/* ===== Wave ===== */
.wave {
  display: flex;
  justify-content: center;
  gap: 6px;
  margin-top: 18px;
}

.wave span {
  width: 6px;
  height: 18px;
  background: linear-gradient(#fb7185, #818cf8);
  border-radius: 3px;
  animation: bounce 1.2s infinite ease-in-out;
}

@keyframes bounce {
  0%, 100% { height: 14px; opacity: 0.4; }
  50% { height: 32px; opacity: 1; }
}

/* ===== Output ===== */
.output {
  position: relative;
  margin-top: 26px;
  display: flex;
  justify-content: center;
}

textarea {
  width: 100%;
  height: 180px;
  resize: none;
  border-radius: 16px;
  padding: 16px;
  font-size: 15px;
  font-weight: 400;
  background: rgba(255, 255, 255, 0.9);
  color: #111;
  border: 1px solid rgba(0, 0, 0, 0.12);
  outline: none;
}

/* Caret */
.caret {
  position: absolute;
  bottom: 18px;
  right: 22px;
  color: #818cf8;
  font-size: 18px;
  animation: blink 1s steps(1) infinite;
}

@keyframes blink {
  50% { opacity: 0; }
}
</style>
