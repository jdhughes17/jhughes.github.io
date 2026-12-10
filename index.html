<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Crossway ESV Audio Bibles — Audio Sampler</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!--
    OPTIONAL ADOBE FONTS (TYPEKIT) FOR "adobe-text-pro":
    If you have an Adobe Fonts kit containing Adobe Text Pro, uncomment and replace YOUR_KIT_ID:
    <link rel="stylesheet" href="https://use.typekit.net/YOUR_KIT_ID.css">
  -->

  <!-- Google Fonts Fallbacks: Crimson Pro (editorial serif fallback for Adobe Text Pro) & Montserrat (geometric fallback for Gotham) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Crimson+Pro:ital,wght@0,400;0,600;1,400&family=Montserrat:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>
    /*
     * OPTIONAL SELF-HOSTED GOTHAM FOR GITHUB PAGES:
     * Place your licensed Gotham .woff2 files in a `./fonts/` folder next to index.html
     * and uncomment the @font-face declarations below:
     *
     * @font-face {
     *   font-family: 'Gotham';
     *   src: url('./fonts/Gotham-Book.woff2') format('woff2');
     *   font-weight: 400;
     *   font-style: normal;
     *   font-display: swap;
     * }
     * @font-face {
     *   font-family: 'Gotham';
     *   src: url('./fonts/Gotham-Medium.woff2') format('woff2');
     *   font-weight: 500;
     *   font-style: normal;
     *   font-display: swap;
     * }
     */

    :root {
      --bg-page: #f8f8f8;
      --text-ui: #1c1c1c;
      --text-muted: rgba(28, 28, 28, 0.45);
      --border-ui: rgba(28, 28, 28, 0.12);
      --surface-ui: rgba(255, 255, 255, 0.72);
      --dot-inactive: rgba(28, 28, 28, 0.22);
      --dot-active: #1c1c1c;
    }

    /* Automatic Dark Mode Theme when Card 11 (Jubilant Sykes) is active */
    body.theme-symphony {
      --bg-page: rgb(10, 10, 10);
      --text-ui: #afaeaa;
      --text-muted: rgba(175, 174, 170, 0.55);
      --border-ui: rgba(175, 174, 170, 0.18);
      --surface-ui: rgba(20, 20, 20, 0.72);
      --dot-inactive: rgba(175, 174, 170, 0.24);
      --dot-active: #afaeaa;
    }

    html, body {
      height: 100dvh;
      margin: 0;
      padding: 0;
      overflow: hidden;
      background-color: var(--bg-page);
      color: var(--text-ui);
      font-family: 'Gotham', 'Gotham SSm A', 'Gotham SSm B', 'Montserrat', sans-serif;
      transition: background-color 0.55s ease, color 0.55s ease;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    /* Top Editorial Header Banner */
    .editorial-banner {
      color: var(--text-ui);
      transition: color 0.55s ease, border-color 0.55s ease;
    }

    .banner-title {
      font-family: "adobe-text-pro", "Adobe Text Pro", "Crimson Pro", Georgia, serif;
      font-weight: 400;
      text-transform: uppercase;
      letter-spacing: 0.1em; /* 100pt tracking in Adobe typography units (100 / 1000 em) */
      font-size: clamp(0.82rem, 1.35vw, 1.02rem);
      line-height: 1.3;
      color: var(--text-ui);
      transition: color 0.55s ease;
    }

    /* UI Controls (Mute Button & Side Arrows) */
    .ui-icon-btn {
      color: var(--text-ui);
      background-color: var(--surface-ui);
      border: 1px solid var(--border-ui);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      transition: color 0.55s ease, background-color 0.55s ease, border-color 0.55s ease, transform 0.2s ease, opacity 0.25s ease;
    }
    .ui-icon-btn:hover:not(:disabled) {
      transform: scale(1.05);
    }
    .ui-icon-btn:active:not(:disabled) {
      transform: scale(0.96);
    }

    /* Subtle pulse ring on sound button before first browser audio unlock gesture */
    .awaiting-audio::after {
      content: "";
      position: absolute;
      inset: -3px;
      border-radius: 9999px;
      border: 1px solid currentColor;
      opacity: 0.35;
      animation: subtlePing 2.4s cubic-bezier(0, 0, 0.2, 1) infinite;
      pointer-events: none;
    }

    @keyframes subtlePing {
      0% { transform: scale(0.96); opacity: 0.42; }
      70% { transform: scale(1.22); opacity: 0; }
      100% { transform: scale(1.22); opacity: 0; }
    }

    /* Strict Vertical 4:7 Carousel Cards */
    .carousel-card {
      aspect-ratio: 4 / 7;
      height: min(66dvh, 560px);
      width: auto;
      border-radius: 14px;
      transition: transform 0.52s cubic-bezier(0.22, 1, 0.36, 1),
                  opacity 0.52s cubic-bezier(0.22, 1, 0.36, 1),
                  box-shadow 0.55s ease,
                  filter 0.52s ease;
      will-change: transform, opacity;
    }

    .carousel-card.is-inactive {
      transform: scale(0.89);
      opacity: 0.44;
      filter: saturate(0.78);
    }

    .carousel-card.is-active {
      transform: scale(1);
      opacity: 1;
      filter: saturate(1);
    }

    /* Narrator Name: Adobe Text Pro, regular (400), normal, exact 10pt */
    .narrator-name {
      font-family: "adobe-text-pro", "Adobe Text Pro", "Crimson Pro", Georgia, serif;
      font-weight: 400;
      font-style: normal;
      font-size: 10pt;
      line-height: 1.32;
      letter-spacing: 0.01em;
      color: #ffffff;
      margin: 0;
      text-shadow: 0 1px 10px rgba(0, 0, 0, 0.45);
      transition: color 0.45s ease;
    }

    /* Narrator Subtitle: Adobe Text Pro, regular (400), italic, exact 8pt */
    .narrator-subtitle {
      font-family: "adobe-text-pro", "Adobe Text Pro", "Crimson Pro", Georgia, serif;
      font-weight: 400;
      font-style: italic;
      font-size: 8pt;
      line-height: 1.35;
      letter-spacing: 0.01em;
      color: #ffffff;
      margin: 4px 0 0 0;
      text-shadow: 0 1px 8px rgba(0, 0, 0, 0.45);
      transition: color 0.45s ease;
    }

    /* Card 11 Special Gold Typography (#84754E) for Jubilant Sykes & ESV Symphony of Scripture */
    .carousel-card[data-gold="true"] .narrator-name,
    .carousel-card[data-gold="true"] .narrator-subtitle {
      color: #84754E;
      text-shadow: 0 2px 14px rgba(0, 0, 0, 0.85);
    }

    /* Hide native scrollbars while preserving smooth scroll, drag & swipe */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Minimal Discreet Pagination Dots */
    .nav-dot {
      height: 6px;
      width: 6px;
      border-radius: 999px;
      background-color: var(--dot-inactive);
      transition: width 0.35s cubic-bezier(0.22, 1, 0.36, 1),
                  background-color 0.55s ease,
                  transform 0.2s ease;
    }
    .nav-dot:hover {
      transform: scale(1.2);
    }
    .nav-dot.is-active {
      width: 20px;
      background-color: var(--dot-active);
    }

    /* Grab cursor feedback for mouse dragging */
    #carousel-track {
      cursor: grab;
    }
    #carousel-track.is-dragging {
      cursor: grabbing;
      scroll-behavior: auto;
      scroll-snap-type: none;
    }
  </style>
</head>
<body class="w-full h-[100dvh] flex flex-col justify-between relative overflow-hidden select-none">

  <!-- Top Editorial Banner -->
  <header role="banner" class="editorial-banner relative z-30 w-full shrink-0">
    <div class="max-w-7xl mx-auto px-5 sm:px-8 pt-6 pb-3 flex items-center justify-center relative">
      <h1 class="banner-title text-center">
        Crossway ESV Audio Bibles
      </h1>

      <!-- Discreet Top-Right Mute / Sound Toggle Button -->
      <button id="mute-btn"
              type="button"
              aria-label="Mute or Unmute Audio"
              title="Toggle Audio"
              class="ui-icon-btn awaiting-audio absolute right-5 sm:right-8 w-9 h-9 rounded-full flex items-center justify-center">
        <!-- Sound On Icon -->
        <svg id="icon-sound-on" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H3v6h3l5 4V5z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M15.54 8.46a5 5 0 010 7.07" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M18.36 5.64a9 9 0 010 12.73" />
        </svg>
        <!-- Sound Muted Icon -->
        <svg id="icon-sound-off" class="w-4 h-4 hidden opacity-70" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H3v6h3l5 4V5z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M22 9l-6 6m0-6l6 6" />
        </svg>
      </button>
    </div>
  </header>

  <!-- Main Horizontal Scroll-Snap Carousel -->
  <main class="relative z-10 flex-1 flex items-center justify-center min-h-0 w-full">
    <!-- Subtle Left / Previous Arrow Button -->
    <button id="prev-btn"
            type="button"
            aria-label="Previous Narrator"
            class="ui-icon-btn hidden sm:flex fixed left-5 lg:left-10 z-30 w-10 h-10 rounded-full items-center justify-center disabled:opacity-20 disabled:pointer-events-none">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
      </svg>
    </button>

    <!-- Horizontal Scroll-Snap Track (Padding centers Card 1 and Card 11 accurately) -->
    <div id="carousel-track"
         class="w-full h-full flex items-center gap-6 sm:gap-9 overflow-x-auto no-scrollbar snap-x snap-mandatory scroll-smooth"
         style="padding-left: calc(50vw - (min(66dvh, 560px) * 4 / 14)); padding-right: calc(50vw - (min(66dvh, 560px) * 4 / 14));">
      <!-- 11 Vertical 4:7 Narrator Cards Injected via JavaScript -->
    </div>

    <!-- Subtle Right / Next Arrow Button -->
    <button id="next-btn"
            type="button"
            aria-label="Next Narrator"
            class="ui-icon-btn hidden sm:flex fixed right-5 lg:right-10 z-30 w-10 h-10 rounded-full items-center justify-center disabled:opacity-20 disabled:pointer-events-none">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
      </svg>
    </button>
  </main>

  <!-- Discreet Bottom Pagination Dots (No "Now Playing" Bar) -->
  <footer class="relative z-20 w-full shrink-0 pb-6 pt-2 flex items-center justify-center">
    <div id="pagination-dots"
         class="flex items-center justify-center gap-2.5 px-4 py-1"
         role="tablist"
         aria-label="Select Audio Bible Sample">
      <!-- 11 Dots Injected via JavaScript -->
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- 11 ESV AUDIO BIBLE SAMPLES & SCROLL-TRIGGERED AUDIO ENGINE            -->
  <!-- ===================================================================== -->
  <script>
    /**
     * =========================================================================
     * GITHUB PAGES CONFIGURATION: 11 ESV AUDIO BIBLE SAMPLES
     * =========================================================================
     * To use your own recorded MP3/WAV samples on GitHub Pages:
     * 1. Upload your audio files to an `./audio/` folder next to `index.html`:
     *      ./audio/01-david-cochran-heath.mp3
     *      ./audio/02-robert-smith.mp3
     *      ./audio/03-kristyn-getty.mp3
     *      ./audio/04-conrad-mbewe.mp3
     *      ./audio/05-michael-reeves.mp3
     *      ./audio/06-jenny-salt.mp3
     *      ./audio/07-ray-ortlund.mp3
     *      ./audio/08-jackie-hill-perry.mp3
     *      ./audio/09-max-mclean.mp3
     *      ./audio/10-thomas-terry.mp3
     *      ./audio/11-jubilant-sykes.mp3
     * 2. Populate each `audioUrl` string below with that relative path.
     *    When `audioUrl` is empty (""), each card seamlessly plays its own distinct
     *    procedural Web Audio loop so scroll-triggered crossfading works immediately.
     */
    const SAMPLES = [
      {
        id: 1,
        name: "David Cochran Heath",
        subtitle: "United States",
        image: "https://images.unsplash.com/photo-1504052434569-70ad5836ab65?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #3b2d20 0%, #5c4632 55%, #1c1917 100%)",
        audioUrl: "", // e.g., "./audio/01-david-cochran-heath.mp3"
        synthPreset: "warmPad"
      },
      {
        id: 2,
        name: "Robert Smith",
        subtitle: "United States",
        image: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #362210 0%, #6e4720 55%, #191716 100%)",
        audioUrl: "", // e.g., "./audio/02-robert-smith.mp3"
        synthPreset: "warmOrgan"
      },
      {
        id: 3,
        name: "Kristyn Getty",
        subtitle: "Northern Ireland",
        image: "https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #1f332a 0%, #3b5949 55%, #111827 100%)",
        audioUrl: "", // e.g., "./audio/03-kristyn-getty.mp3"
        synthPreset: "celticHarp"
      },
      {
        id: 4,
        name: "Conrad Mbewe",
        subtitle: "Zambia",
        image: "https://images.unsplash.com/photo-1469474968028-56623f02e42e?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #3f1d0d 0%, #783f1d 55%, #1c1917 100%)",
        audioUrl: "", // e.g., "./audio/04-conrad-mbewe.mp3"
        synthPreset: "deepCelloDrone"
      },
      {
        id: 5,
        name: "Michael Reeves",
        subtitle: "United Kingdom",
        image: "https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #172a38 0%, #2e4d63 55%, #0f172a 100%)",
        audioUrl: "", // e.g., "./audio/05-michael-reeves.mp3"
        synthPreset: "cathedralChimes"
      },
      {
        id: 6,
        name: "Jenny Salt",
        subtitle: "Australia",
        image: "https://images.unsplash.com/photo-1475924156734-496f6cac6ec1?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #173635 0%, #2e5e5c 55%, #0f172a 100%)",
        audioUrl: "", // e.g., "./audio/06-jenny-salt.mp3"
        synthPreset: "morningArpeggio"
      },
      {
        id: 7,
        name: "Ray Ortlund",
        subtitle: "United States",
        image: "https://images.unsplash.com/photo-1501854140801-50d01698950b?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #1e293b 0%, #3d4d63 55%, #0f172a 100%)",
        audioUrl: "", // e.g., "./audio/07-ray-ortlund.mp3"
        synthPreset: "pastoralRhodes"
      },
      {
        id: 8,
        name: "Jackie Hill Perry",
        subtitle: "United States",
        image: "https://images.unsplash.com/photo-1490730141103-6cac27aaab94?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #2e1c38 0%, #573b66 55%, #18181b 100%)",
        audioUrl: "", // e.g., "./audio/08-jackie-hill-perry.mp3"
        synthPreset: "soulfulKeys"
      },
      {
        id: 9,
        name: "Max McLean",
        subtitle: "United States",
        image: "https://images.unsplash.com/photo-1457369804613-52c61a468e7d?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #361c0c 0%, #63371a 55%, #171717 100%)",
        audioUrl: "", // e.g., "./audio/09-max-mclean.mp3"
        synthPreset: "dramaticStrings"
      },
      {
        id: 10,
        name: "Thomas Terry",
        subtitle: "United States",
        image: "https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(160deg, #262423 0%, #4a4644 55%, #0c0a09 100%)",
        audioUrl: "", // e.g., "./audio/10-thomas-terry.mp3"
        synthPreset: "gentlePulse"
      },
      {
        id: 11,
        name: "Jubilant Sykes",
        subtitle: "ESV Symphony of Scripture",
        darkTheme: true,
        textColor: "#84754E",
        image: "https://images.unsplash.com/photo-1514320291840-2e0a9bf2a9ae?auto=format&fit=crop&w=900&q=80",
        fallbackGradient: "linear-gradient(165deg, #121211 0%, #090909 55%, #030303 100%)",
        audioUrl: "", // e.g., "./audio/11-jubilant-sykes.mp3"
        synthPreset: "symphonyOfScripture"
      }
    ];

    /**
     * =========================================================================
     * HYBRID WEB AUDIO & HTML5 AUDIO ENGINE (SILENT UNLOCK + CROSSFADE)
     * =========================================================================
     */
    class HybridAudioEngine {
      constructor() {
        this.ctx = null;
        this.masterGain = null;
        this.volume = 0.76;
        this.isMuted = false;
        this.isPlaying = true;
        this.isUnlocked = false;
        this.currentSession = null;
        this.activeIndex = 0;
      }

      initContext() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (!AudioCtx) return false;
          this.ctx = new AudioCtx();
          this.masterGain = this.ctx.createGain();
          this.masterGain.gain.value = this.isMuted ? 0 : this.volume;
          this.masterGain.connect(this.ctx.destination);
        }
        if (this.ctx.state === "suspended") {
          this.ctx.resume();
        }
        this.isUnlocked = this.ctx.state === "running";
        return this.isUnlocked;
      }

      unlockAndPlayCurrent() {
        if (!this.ctx) {
          this.initContext();
        }
        if (this.ctx && this.ctx.state === "suspended") {
          this.ctx.resume().then(() => {
            this.isUnlocked = true;
            if (!this.currentSession && this.isPlaying && !this.isMuted) {
              this.playSample(this.activeIndex);
            }
          }).catch(() => {});
        } else if (this.ctx) {
          this.isUnlocked = true;
          if (!this.currentSession && this.isPlaying && !this.isMuted) {
            this.playSample(this.activeIndex);
          }
        }
      }

      toggleMute() {
        this.isMuted = !this.isMuted;
        if (!this.ctx) {
          this.initContext();
        }
        if (this.masterGain && this.ctx) {
          const target = this.isMuted ? 0 : this.volume;
          this.masterGain.gain.setTargetAtTime(target, this.ctx.currentTime, 0.04);
        }
        if (!this.isMuted && !this.currentSession && this.isPlaying) {
          this.unlockAndPlayCurrent();
        }
        return this.isMuted;
      }

      toggleCardPause() {
        if (!this.isUnlocked) {
          this.unlockAndPlayCurrent();
          return true;
        }
        this.isPlaying = !this.isPlaying;
        if (this.isPlaying) {
          this.playSample(this.activeIndex);
        } else {
          this.stopCurrentSession(0.25);
        }
        return this.isPlaying;
      }

      stopCurrentSession(fadeSeconds = 0.36) {
        if (!this.currentSession) return;
        const session = this.currentSession;
        this.currentSession = null;

        session.timers.forEach((id) => clearInterval(id));
        session.timeouts.forEach((id) => clearTimeout(id));

        if (this.ctx && session.gainNode) {
          try {
            const now = this.ctx.currentTime;
            session.gainNode.gain.cancelScheduledValues(now);
            session.gainNode.gain.setValueAtTime(session.gainNode.gain.value, now);
            session.gainNode.gain.linearRampToValueAtTime(0.0001, now + fadeSeconds);
          } catch (e) {}
        }

        setTimeout(() => {
          if (session.audioEl) {
            session.audioEl.pause();
            session.audioEl.src = "";
          }
          session.nodes.forEach((node) => {
            try {
              if (node.stop) node.stop();
              if (node.disconnect) node.disconnect();
            } catch (e) {}
          });
          if (session.gainNode) {
            try { session.gainNode.disconnect(); } catch (e) {}
          }
        }, fadeSeconds * 1000 + 60);
      }

      playSample(index) {
        this.activeIndex = index;
        if (!this.ctx) return;
        if (this.ctx.state === "suspended") {
          this.ctx.resume().catch(() => {});
        }
        if (!this.isPlaying) return;

        this.stopCurrentSession(0.36);

        const sample = SAMPLES[index];
        const session = {
          index,
          gainNode: this.ctx.createGain(),
          nodes: [],
          timers: [],
          timeouts: [],
          audioEl: null
        };

        const now = this.ctx.currentTime;
        session.gainNode.gain.setValueAtTime(0.0001, now);
        session.gainNode.gain.linearRampToValueAtTime(1.0, now + 0.42);
        session.gainNode.connect(this.masterGain);

        this.currentSession = session;

        if (sample.audioUrl && sample.audioUrl.trim() !== "") {
          this.playExternalAudioFile(sample.audioUrl.trim(), session, sample.synthPreset);
        } else {
          this.startSynthPreset(sample.synthPreset, session);
        }
      }

      playExternalAudioFile(url, session, fallbackPreset) {
        try {
          const audio = new Audio();
          audio.crossOrigin = "anonymous";
          audio.src = url;
          audio.loop = true;
          session.audioEl = audio;

          const mediaSource = this.ctx.createMediaElementSource(audio);
          mediaSource.connect(session.gainNode);
          session.nodes.push(mediaSource);

          audio.play().catch(() => {
            if (this.currentSession === session) {
              this.startSynthPreset(fallbackPreset, session);
            }
          });
        } catch (err) {
          this.startSynthPreset(fallbackPreset, session);
        }
      }

      triggerNote(session, {
        freq = 220,
        type = "sine",
        attack = 0.03,
        decay = 0.85,
        peak = 0.15,
        filterFreq = 1500,
        detune = 0
      }) {
        if (!this.ctx || this.currentSession !== session) return;
        const now = this.ctx.currentTime;

        const osc = this.ctx.createOscillator();
        const filter = this.ctx.createBiquadFilter();
        const env = this.ctx.createGain();

        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        if (detune) osc.detune.setValueAtTime(detune, now);

        filter.type = "lowpass";
        filter.frequency.setValueAtTime(filterFreq, now);

        env.gain.setValueAtTime(0.0001, now);
        env.gain.linearRampToValueAtTime(peak, now + attack);
        env.gain.exponentialRampToValueAtTime(0.0001, now + attack + decay);

        osc.connect(filter);
        filter.connect(env);
        env.connect(session.gainNode);

        osc.start(now);
        osc.stop(now + attack + decay + 0.06);
      }

      startSynthPreset(preset, session) {
        const ctx = this.ctx;

        switch (preset) {
          // 1. David Cochran Heath — Warm Horizon Pad
          case "warmPad": {
            const chords = [
              [130.81, 196.00, 261.63, 329.63],
              [110.00, 164.81, 220.00, 329.63],
              [174.61, 220.00, 261.63, 349.23],
              [196.00, 246.94, 293.66, 392.00]
            ];
            let step = 0;
            const play = () => {
              chords[step % chords.length].forEach((f, idx) => {
                this.triggerNote(session, {
                  freq: f,
                  type: idx % 2 === 0 ? "triangle" : "sawtooth",
                  attack: 0.85,
                  decay: 2.6,
                  peak: 0.072,
                  filterFreq: 880,
                  detune: (idx - 1.5) * 5
                });
              });
              step++;
            };
            play();
            session.timers.push(setInterval(play, 2700));
            break;
          }

          // 2. Robert Smith — Warm Chorale Organ Swell
          case "warmOrgan": {
            const chords = [
              [146.83, 220.00, 293.66, 369.99],
              [196.00, 246.94, 293.66, 392.00],
              [146.83, 220.00, 293.66, 440.00],
              [164.81, 220.00, 277.18, 369.99]
            ];
            let idx = 0;
            const play = () => {
              chords[idx % chords.length].forEach((f, k) => {
                this.triggerNote(session, {
                  freq: f, type: "sine", attack: 0.7, decay: 2.2, peak: 0.105, filterFreq: 1300, detune: k * 3
                });
                this.triggerNote(session, {
                  freq: f * 2, type: "triangle", attack: 0.7, decay: 1.9, peak: 0.032, filterFreq: 1600
                });
              });
              idx++;
            };
            play();
            session.timers.push(setInterval(play, 2600));
            break;
          }

          // 3. Kristyn Getty — Gentle Celtic Harp Plucks
          case "celticHarp": {
            const notes = [293.66, 369.99, 440.00, 587.33, 554.37, 440.00, 369.99, 329.63];
            let i = 0;
            const pluck = () => {
              const f = notes[i % notes.length];
              this.triggerNote(session, { freq: f, type: "triangle", attack: 0.01, decay: 1.05, peak: 0.16, filterFreq: 2200 });
              this.triggerNote(session, { freq: f * 2, type: "sine", attack: 0.006, decay: 0.4, peak: 0.038, filterFreq: 3100 });
              i++;
            };
            pluck();
            session.timers.push(setInterval(pluck, 350));
            break;
          }

          // 4. Conrad Mbewe — Resonant Warm Cello & Bass Drone
          case "deepCelloDrone": {
            const freqs = [65.41, 98.00, 130.81, 196.00, 246.94];
            freqs.forEach((f, idx) => {
              const osc = ctx.createOscillator();
              const filter = ctx.createBiquadFilter();
              const lfo = ctx.createOscillator();
              const lfoGain = ctx.createGain();
              const voiceGain = ctx.createGain();

              osc.type = idx < 2 ? "sine" : "sawtooth";
              osc.frequency.value = f;
              osc.detune.value = (idx - 2) * 6;

              filter.type = "lowpass";
              filter.frequency.value = 290 + idx * 110;

              lfo.type = "sine";
              lfo.frequency.value = 0.1 + idx * 0.04;
              lfoGain.gain.value = 110;

              voiceGain.gain.value = idx < 2 ? 0.125 : 0.042;

              lfo.connect(lfoGain);
              lfoGain.connect(filter.frequency);
              osc.connect(filter);
              filter.connect(voiceGain);
              voiceGain.connect(session.gainNode);

              osc.start();
              lfo.start();
              session.nodes.push(osc, lfo, filter, voiceGain);
            });
            break;
          }

          // 5. Michael Reeves — Clear Crystalline Bell Harmonics
          case "cathedralChimes": {
            const bells = [440.00, 554.37, 659.25, 880.00, 659.25, 587.33, 554.37, 493.88];
            let idx = 0;
            const chime = () => {
              const base = bells[idx % bells.length];
              this.triggerNote(session, { freq: base, type: "sine", attack: 0.012, decay: 1.9, peak: 0.125, filterFreq: 3800 });
              this.triggerNote(session, { freq: base * 2.0, type: "sine", attack: 0.006, decay: 0.7, peak: 0.036, filterFreq: 4800 });
              idx++;
            };
            chime();
            session.timers.push(setInterval(chime, 560));
            break;
          }

          // 6. Jenny Salt — Bright Acoustic Morning Arpeggio
          case "morningArpeggio": {
            const notes = [329.63, 415.30, 493.88, 659.25, 493.88, 415.30, 369.99, 493.88];
            let step = 0;
            const arp = () => {
              const f = notes[step % notes.length];
              this.triggerNote(session, { freq: f, type: "triangle", attack: 0.012, decay: 0.68, peak: 0.135, filterFreq: 2050 });
              step++;
            };
            arp();
            session.timers.push(setInterval(arp, 290));
            break;
          }

          // 7. Ray Ortlund — Warm Devotional Piano / Rhodes Chords
          case "pastoralRhodes": {
            const chords = [
              [261.63, 329.63, 392.00, 493.88],
              [220.00, 261.63, 329.63, 392.00],
              [174.61, 220.00, 261.63, 329.63],
              [196.00, 246.94, 293.66, 349.23]
            ];
            let step = 0;
            const play = () => {
              const chord = chords[step % chords.length];
              chord.forEach((f, idx) => {
                const tid = setTimeout(() => {
                  this.triggerNote(session, {
                    freq: f, type: "sine", attack: 0.02, decay: 1.9, peak: 0.105, filterFreq: 1400
                  });
                }, idx * 55);
                session.timeouts.push(tid);
              });
              step++;
            };
            play();
            session.timers.push(setInterval(play, 2150));
            break;
          }

          // 8. Jackie Hill Perry — Expressive Soulful Minor-9 Progression
          case "soulfulKeys": {
            const chords = [
              [220.00, 261.63, 329.63, 392.00, 493.88],
              [174.61, 220.00, 261.63, 329.63, 392.00],
              [146.83, 220.00, 261.63, 329.63, 440.00],
              [164.81, 246.94, 311.13, 392.00]
            ];
            let tick = 0;
            const loop = () => {
              if (tick % 4 === 0) {
                const c = chords[Math.floor(tick / 4) % chords.length];
                c.forEach((f, i) => {
                  this.triggerNote(session, {
                    freq: f, type: "triangle", attack: 0.04, decay: 1.6, peak: 0.082, filterFreq: 1200, detune: i * 3
                  });
                });
              }
              if (tick % 2 === 0) {
                this.triggerNote(session, { freq: 55, type: "sine", attack: 0.012, decay: 0.32, peak: 0.16, filterFreq: 180 });
              }
              tick++;
            };
            loop();
            session.timers.push(setInterval(loop, 430));
            break;
          }

          // 9. Max McLean — Dramatic Listener's String Fifths
          case "dramaticStrings": {
            const roots = [73.42, 65.41, 58.27, 65.41];
            let idx = 0;
            const swell = () => {
              const r = roots[idx % roots.length];
              [r, r * 1.5, r * 2, r * 3].forEach((freq, k) => {
                this.triggerNote(session, {
                  freq,
                  type: "sawtooth",
                  attack: 1.1,
                  decay: 2.3,
                  peak: k === 0 ? 0.145 : 0.062,
                  filterFreq: 1020,
                  detune: (k - 1.5) * 7
                });
              });
              idx++;
            };
            swell();
            session.timers.push(setInterval(swell, 3000));
            break;
          }

          // 10. Thomas Terry — Contemplative Piano-Like Motif
          case "gentlePulse": {
            const motif = [261.63, 392.00, 329.63, 293.66, 261.63, 329.63, 392.00, 523.25];
            let step = 0;
            const pulse = () => {
              const f = motif[step % motif.length];
              this.triggerNote(session, { freq: f, type: "triangle", attack: 0.015, decay: 0.9, peak: 0.135, filterFreq: 1750 });
              if (step % 4 === 0) {
                this.triggerNote(session, { freq: f / 2, type: "sine", attack: 0.03, decay: 1.6, peak: 0.145, filterFreq: 600 });
              }
              step++;
            };
            pulse();
            session.timers.push(setInterval(pulse, 430));
            break;
          }

          // 11. Jubilant Sykes — "ESV Symphony of Scripture" (Rich Orchestral Symphonic Progression)
          case "symphonyOfScripture":
          default: {
            const symphonicChords = [
              [77.78, 155.56, 233.08, 311.13, 392.00, 466.16, 587.33],
              [65.41, 130.81, 196.00, 293.66, 392.00, 466.16],
              [103.83, 207.65, 261.63, 311.13, 392.00, 587.33],
              [116.54, 233.08, 349.23, 440.00, 523.25, 698.46]
            ];
            const soloMelody = [587.33, 622.25, 783.99, 698.46];

            let bar = 0;
            const playSymphonyBar = () => {
              const chord = symphonicChords[bar % symphonicChords.length];
              chord.forEach((freq, k) => {
                this.triggerNote(session, {
                  freq,
                  type: k < 2 ? "triangle" : "sawtooth",
                  attack: 1.35,
                  decay: 3.1,
                  peak: k === 0 ? 0.16 : 0.056,
                  filterFreq: 1250 + k * 90,
                  detune: (k - 3) * 6
                });
              });

              const soloFreq = soloMelody[bar % soloMelody.length];
              const tid = setTimeout(() => {
                this.triggerNote(session, {
                  freq: soloFreq,
                  type: "triangle",
                  attack: 0.45,
                  decay: 2.1,
                  peak: 0.095,
                  filterFreq: 1900,
                  detune: 4
                });
              }, 1100);
              session.timeouts.push(tid);

              bar++;
            };

            playSymphonyBar();
            session.timers.push(setInterval(playSymphonyBar, 3600));
            break;
          }
        }
      }
    }

    /**
     * =========================================================================
     * UI RENDERING, SCROLL-SNAP DETECTION & THEME TRANSITION CONTROLLER
     * =========================================================================
     */
    document.addEventListener("DOMContentLoaded", () => {
      const audioEngine = new HybridAudioEngine();

      const trackEl = document.getElementById("carousel-track");
      const paginationDots = document.getElementById("pagination-dots");
      const prevBtn = document.getElementById("prev-btn");
      const nextBtn = document.getElementById("next-btn");
      const muteBtn = document.getElementById("mute-btn");
      const iconSoundOn = document.getElementById("icon-sound-on");
      const iconSoundOff = document.getElementById("icon-sound-off");

      let activeIndex = 0;
      const cardElements = [];
      const dotButtons = [];

      // 1. Build the 11 Vertical 4:7 Cards and Minimal Pagination Dots
      SAMPLES.forEach((sample, index) => {
        const card = document.createElement("article");
        card.dataset.index = index;
        if (sample.textColor === "#84754E") {
          card.dataset.gold = "true";
        }

        card.className = `carousel-card snap-center shrink-0 overflow-hidden relative flex flex-col items-center justify-center text-center cursor-pointer ${
          index === 0 ? "is-active" : "is-inactive"
        }`;
        card.style.background = sample.fallbackGradient;

        // Card 11 uses a deeper dark obsidian/charcoal scrim so #84754E stands out crisply and elegantly
        const scrimStyle = sample.darkTheme
          ? "background: radial-gradient(circle at 50% 50%, rgba(10,10,10,0.78) 0%, rgba(8,8,8,0.68) 58%, rgba(5,5,5,0.84) 100%);"
          : "background: radial-gradient(circle at 50% 50%, rgba(0,0,0,0.48) 0%, rgba(0,0,0,0.32) 60%, rgba(0,0,0,0.48) 100%);";

        const imgFilterClass = sample.darkTheme
          ? "brightness-[0.55] contrast-[1.08] saturate-[0.35]"
          : "";

        card.innerHTML = `
          <!-- Atmospheric Editorial Photography -->
          <img src="${sample.image}"
               alt="${sample.name}"
               loading="eager"
               draggable="false"
               onerror="this.style.opacity='0'"
               class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 hover:scale-[1.03] pointer-events-none ${imgFilterClass}" />

          <!-- Subtle Editorial Scrim Overlay -->
          <div class="absolute inset-0 pointer-events-none" style="${scrimStyle}"></div>

          <!-- Centered Narrator Name (10pt) & Subtitle (8pt Italic) ONLY -->
          <div class="relative z-10 px-5 flex flex-col items-center justify-center text-center pointer-events-none">
            <h2 class="narrator-name" ${sample.textColor ? `style="color: ${sample.textColor};"` : ""}>${sample.name}</h2>
            <p class="narrator-subtitle" ${sample.textColor ? `style="color: ${sample.textColor};"` : ""}>${sample.subtitle}</p>
          </div>
        `;

        trackEl.appendChild(card);
        cardElements.push(card);

        // Pagination Dot
        const dot = document.createElement("button");
        dot.type = "button";
        dot.setAttribute("role", "tab");
        dot.setAttribute("aria-selected", index === 0 ? "true" : "false");
        dot.setAttribute("aria-label", `${sample.name} — ${sample.subtitle}`);
        dot.className = `nav-dot ${index === 0 ? "is-active" : ""}`;
        dot.addEventListener("click", () => {
          handleFirstGestureUnlock();
          scrollToCard(index);
        });
        paginationDots.appendChild(dot);
        dotButtons.push(dot);
      });

      // Apply initial card elevation shadow
      function applyCardShadows() {
        const sample = SAMPLES[activeIndex];
        cardElements.forEach((card, idx) => {
          if (idx === activeIndex) {
            card.style.boxShadow = sample.darkTheme
              ? "0 28px 60px -15px rgba(0, 0, 0, 0.92), 0 0 0 1px rgba(132, 117, 78, 0.28)"
              : "0 24px 48px -14px rgba(0, 0, 0, 0.22)";
          } else {
            card.style.boxShadow = "0 12px 28px -12px rgba(0, 0, 0, 0.12)";
          }
        });
      }
      applyCardShadows();

      // 2. Smooth Scroll to Card Index (0 – 10)
      function scrollToCard(index) {
        const clamped = Math.max(0, Math.min(SAMPLES.length - 1, index));
        const targetCard = cardElements[clamped];
        if (!targetCard) return;

        const trackCenter = trackEl.clientWidth / 2;
        const cardCenter = targetCard.offsetLeft + targetCard.offsetWidth / 2;
        trackEl.scrollTo({
          left: cardCenter - trackCenter,
          behavior: "smooth"
        });
      }

      // 3. Active Card Update, Dark Mode Transition (Card 11), & Crossfade Audio Trigger
      function setActiveCard(newIndex, forceAudio = false) {
        if (newIndex === activeIndex && !forceAudio) return;
        activeIndex = newIndex;
        const sample = SAMPLES[activeIndex];

        // Smoothly toggle Dark Mode (`rgb(10, 10, 10)` background & `#afaeaa` UI chrome) on Card 11
        if (sample.darkTheme) {
          document.body.classList.add("theme-symphony");
        } else {
          document.body.classList.remove("theme-symphony");
        }

        // Update Active/Inactive Cards
        cardElements.forEach((card, idx) => {
          card.classList.toggle("is-active", idx === activeIndex);
          card.classList.toggle("is-inactive", idx !== activeIndex);
        });
        applyCardShadows();

        // Update Pagination Dots
        dotButtons.forEach((dot, idx) => {
          const isCurrent = idx === activeIndex;
          dot.classList.toggle("is-active", isCurrent);
          dot.setAttribute("aria-selected", isCurrent ? "true" : "false");
        });

        // Update Side Arrow Disabled States
        prevBtn.disabled = activeIndex === 0;
        nextBtn.disabled = activeIndex === SAMPLES.length - 1;

        // Trigger Unique Audio Sample Crossfade
        audioEngine.activeIndex = activeIndex;
        if (audioEngine.isUnlocked && audioEngine.isPlaying) {
          audioEngine.playSample(activeIndex);
        }
      }

      // 4. Scroll-Center Detection + IntersectionObserver
      let scrollRaf = null;
      function detectCenteredCard() {
        const trackRect = trackEl.getBoundingClientRect();
        const viewportCenter = trackRect.left + trackRect.width / 2;

        let closestIdx = activeIndex;
        let minDistance = Infinity;

        cardElements.forEach((card, idx) => {
          const rect = card.getBoundingClientRect();
          const cardCenter = rect.left + rect.width / 2;
          const dist = Math.abs(cardCenter - viewportCenter);
          if (dist < minDistance) {
            minDistance = dist;
            closestIdx = idx;
          }
        });

        if (closestIdx !== activeIndex) {
          setActiveCard(closestIdx);
        }
      }

      trackEl.addEventListener("scroll", () => {
        if (scrollRaf) cancelAnimationFrame(scrollRaf);
        scrollRaf = requestAnimationFrame(detectCenteredCard);
      }, { passive: true });

      if ("IntersectionObserver" in window) {
        const observer = new IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting && entry.intersectionRatio >= 0.78) {
                const idx = Number(entry.target.dataset.index);
                if (!Number.isNaN(idx) && idx !== activeIndex) {
                  setActiveCard(idx);
                }
              }
            });
          },
          { root: trackEl, threshold: [0.78] }
        );
        cardElements.forEach((card) => observer.observe(card));
      }

      // 5. Mouse Wheel Horizontal Translation & Mouse Drag-to-Scroll Support
      trackEl.addEventListener("wheel", (e) => {
        handleFirstGestureUnlock();
        if (Math.abs(e.deltaY) > Math.abs(e.deltaX)) {
          e.preventDefault();
          trackEl.scrollBy({ left: e.deltaY * 1.05, behavior: "auto" });
        }
      }, { passive: false });

      let isPointerDown = false;
      let dragMoved = false;
      let startX = 0;
      let startScrollLeft = 0;

      trackEl.addEventListener("mousedown", (e) => {
        if (e.button !== 0) return;
        isPointerDown = true;
        dragMoved = false;
        startX = e.pageX;
        startScrollLeft = trackEl.scrollLeft;
      });

      window.addEventListener("mousemove", (e) => {
        if (!isPointerDown) return;
        const dx = e.pageX - startX;
        if (Math.abs(dx) > 6) {
          dragMoved = true;
          trackEl.classList.add("is-dragging");
          trackEl.scrollLeft = startScrollLeft - dx;
        }
      });

      window.addEventListener("mouseup", () => {
        if (!isPointerDown) return;
        isPointerDown = false;
        if (dragMoved) {
          trackEl.classList.remove("is-dragging");
          // Snap cleanly to the nearest card after mouse drag release
          detectCenteredCard();
          scrollToCard(activeIndex);
        }
      });

      // Clicking an off-center card centers it; clicking the active card toggles play/pause
      cardElements.forEach((card, index) => {
        card.addEventListener("click", () => {
          if (dragMoved) return;
          handleFirstGestureUnlock();
          if (activeIndex !== index) {
            scrollToCard(index);
          } else {
            audioEngine.toggleCardPause();
          }
        });
      });

      // 6. Silent First-Interaction Audio Unlock (No Popup Modal)
      let gestureUnlocked = false;
      function handleFirstGestureUnlock() {
        if (gestureUnlocked) return;
        audioEngine.unlockAndPlayCurrent();
        if (audioEngine.ctx && (audioEngine.ctx.state === "running" || audioEngine.isUnlocked)) {
          gestureUnlocked = true;
          muteBtn.classList.remove("awaiting-audio");
        }
      }

      // Attempt quiet immediate start if browser permits autoplay; otherwise unlock on first gesture
      try {
        const unlockedImmediately = audioEngine.initContext();
        if (unlockedImmediately) {
          gestureUnlocked = true;
          muteBtn.classList.remove("awaiting-audio");
          audioEngine.playSample(0);
        }
      } catch (e) {}

      ["pointerdown", "touchstart", "keydown", "click"].forEach((evtName) => {
        window.addEventListener(evtName, () => {
          if (!gestureUnlocked) {
            audioEngine.unlockAndPlayCurrent();
            setTimeout(() => {
              if (audioEngine.ctx && audioEngine.ctx.state === "running") {
                gestureUnlocked = true;
                muteBtn.classList.remove("awaiting-audio");
              }
            }, 60);
          }
        }, { passive: true });
      });

      // 7. Top-Right Mute Button, Side Arrows & Keyboard Navigation
      muteBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        const muted = audioEngine.toggleMute();
        gestureUnlocked = true;
        muteBtn.classList.remove("awaiting-audio");
        iconSoundOn.classList.toggle("hidden", muted);
        iconSoundOff.classList.toggle("hidden", !muted);
      });

      prevBtn.addEventListener("click", () => {
        handleFirstGestureUnlock();
        scrollToCard(activeIndex - 1);
      });

      nextBtn.addEventListener("click", () => {
        handleFirstGestureUnlock();
        scrollToCard(activeIndex + 1);
      });

      window.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") {
          e.preventDefault();
          handleFirstGestureUnlock();
          scrollToCard(activeIndex + 1);
        } else if (e.key === "ArrowLeft") {
          e.preventDefault();
          handleFirstGestureUnlock();
          scrollToCard(activeIndex - 1);
        } else if (e.key === "m" || e.key === "M") {
          muteBtn.click();
        }
      });

      window.addEventListener("resize", () => {
        scrollToCard(activeIndex);
      });

      // Initialize button disabled state
      prevBtn.disabled = true;
      nextBtn.disabled = false;
    });
  </script>
</body>
</html>
