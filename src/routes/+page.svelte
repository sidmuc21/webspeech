<script lang="ts">
    import { onMount } from "svelte";
  
    let recognition: any;
    let recognizing = false;
    let transcript = "";
    let speakText = "";
    let voices: SpeechSynthesisVoice[] = [];
    let selectedVoice = "";
  
    onMount(() => {
      // Speech Recognition
      const SpeechRecognition =
        (window as any).SpeechRecognition || (window as any).webkitSpeechRecognition;
  
      if (SpeechRecognition) {
        recognition = new SpeechRecognition();
        recognition.lang = "en-US";
  
        recognition.onresult = (e: any) => {
          transcript = Array.from(e.results).map((r) => r[0].transcript).join("");
        };
  
        recognition.onend = () => {
          recognizing = false;
        };
      }
  
      // Load voices
      function loadVoices() {
        voices = speechSynthesis.getVoices();
        if (voices.length && !selectedVoice) selectedVoice = voices[0].name;
      }
  
      loadVoices();
      speechSynthesis.onvoiceschanged = loadVoices;
    });
  
    function toggleRecognition() {
      if (!recognition) return;
      if (recognizing) {
        recognition.stop();
      } else {
        recognition.start();
      }
      recognizing = !recognizing;
    }
  
    function speak() {
      if (!speakText) return;
      const u = new SpeechSynthesisUtterance(speakText);
      u.voice = voices.find((v) => v.name === selectedVoice) || null;
      speechSynthesis.speak(u);
    }
  </script>
  
  <div class="flex flex-col min-h-screen">
    <header class="p-6 text-center text-3xl font-bold font-dm text-white bg-linear-to-r from-blue-500 to-green-500">Web Speech API</header>
  
    <main class="flex-1 p-6 grid gap-6 sm:grid-cols-2">
      <section class="p-4 rounded-xl border-2 border-blue-500">
        <h2 class="text-lg font-semibold mb-2 font-dm text-blue-500">Speech Recognition</h2>
        <textarea
          class="w-full p-2 border border-gray-400 rounded resize-none mb-3"
          rows="5"
          readonly
          bind:value={transcript}
        ></textarea>
        <button
          class="bg-blue-500 hover:bg-blue-600 text-white py-2 px-4 rounded font-dm"
          on:click={toggleRecognition}
        >
          {recognizing ? "Stop" : "Start"}
        </button>
      </section>
  
      <section class="p-4 rounded-xl border-2 border-green-500">
        <h2 class="text-lg font-semibold mb-2 font-dm text-green-500">Speech Synthesis</h2>
        <textarea
          class="w-full p-2 border border-gray-400 rounded resize-none mb-3"
          rows="5"
          bind:value={speakText}
          placeholder="Type something"
        ></textarea>
        <div class="flex items-center gap-2">
          <select class="flex-1 border rounded p-2 font-dm" bind:value={selectedVoice}>
            {#each voices as v}
              <option value={v.name}>{v.name}</option>
            {/each}
          </select>
          <button
          class="bg-green-500 hover:bg-green-600 text-white py-2 px-4 rounded font-dm"
            on:click={speak}
          >
            Speak
          </button>
        </div>
      </section>
    </main>
  
    <footer class="p-4 text-center text-sm font-dm bg-linear-to-r from-blue-500 to-green-500"></footer>
  </div>
  