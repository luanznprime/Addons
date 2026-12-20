<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jukeblock Custom — 50+ Músicas</title>
  <script src="https://cloudflare.com"></script>
  <style>
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: #121212; color: #fff; margin: 0; padding: 16px; max-width: 600px; margin: 0 auto; }
    h1 { color: #1DB954; font-size: 24px; margin-bottom: 4px; }
    p.sub { color: #b3b3b3; font-size: 14px; margin-top: 0; margin-bottom: 20px; }
    .card { background: #181818; padding: 16px; border-radius: 12px; margin-bottom: 16px; border: 1px solid #282828; }
    .step { font-weight: bold; font-size: 16px; margin-bottom: 10px; display: block; }
    input[type="file"] { width: 100%; background: #242424; padding: 10px; border-radius: 8px; color: #fff; }
    .track { background: #242424; padding: 10px; border-radius: 8px; margin-top: 10px; display: flex; flex-direction: column; gap: 6px; }
    .track-header { display: flex; justify-content: space-between; font-size: 12px; color: #1DB954; font-weight: bold; }
    input[type="text"] { background: #121212; border: 1px solid #333; color: #fff; padding: 8px; border-radius: 6px; width: 100%; }
    button { background: #1DB954; color: #000; border: none; width: 100%; padding: 14px; font-size: 16px; font-weight: bold; border-radius: 25px; cursor: pointer; margin-top: 10px; }
    button:disabled { background: #535353; color: #b3b3b3; }
    #status { text-align: center; color: #1DB954; font-size: 14px; margin-top: 12px; }
  </style>
</head>
<body>
  <h1>♫ Jukeblock Ilimitado</h1>
  <p class="sub">Adicione 50+ músicas no seu addon direto pelo celular.</p>

  <div class="card">
    <span class="step">1. Escolha seu Jukeblock.mcaddon base</span>
    <input type="file" id="basePack" accept=".mcaddon,.zip">
  </div>

  <div class="card">
    <span class="step">2. Escolha suas músicas (.ogg)</span>
    <input type="file" id="audioFiles" accept=".ogg" multiple>
    <div id="trackList"></div>
  </div>

  <button id="buildBtn" disabled>Gerar e Baixar .mcaddon</button>
  <div id="status"></div>

  <script>
    const baseInput = document.getElementById('basePack');
    const audioInput = document.getElementById('audioFiles');
    const trackList = document.getElementById('trackList');
    const buildBtn = document.getElementById('buildBtn');
    const status = document.getElementById('status');
    let tracks = [];

    function checkReady() {
      buildBtn.disabled = !(baseInput.files.length && tracks.length);
    }

    baseInput.addEventListener('change', checkReady);

    audioInput.addEventListener('change', async (e) => {
      status.textContent = 'Lendo duração das músicas...';
      tracks = [];
      const files = Array.from(e.target.files);
      for (let f of files) {
        const dur = await getDuration(f);
        tracks.push({ file: f, title: f.name.replace(/\.ogg$/i, ''), artist: '', duration: Math.ceil(dur) });
      }
      renderTracks();
      status.textContent = `${tracks.length} músicas carregadas!`;
      checkReady();
    });

    function getDuration(file) {
      return new Promise(res => {
        const a = document.createElement('audio');
        a.src = URL.createObjectURL(file);
        a.onloadedmetadata = () => { URL.revokeObjectURL(a.src); res(a.duration || 180); };
        a.onerror = () => res(180);
      });
    }

    function renderTracks() {
      trackList.innerHTML = '';
      tracks.forEach((t, i) => {
        const num = String(i + 1).padStart(2, '0');
        const div = document.createElement('div');
        div.className = 'track';
        div.innerHTML = `
          <div class="track-header"><span>Faixa #${num}</span><span>${t.duration}s</span></div>
          <input type="text" value="${t.title}" placeholder="Nome da música" oninput="tracks[${i}].title=this.value">
          <input type="text" value="${t.artist}" placeholder="Artista (opcional)" oninput="tracks[${i}].artist=this.value">
        `;
        trackList.appendChild(div);
      });
    }

    buildBtn.addEventListener('click', async () => {
      try {
        buildBtn.disabled = true;
        status.textContent = 'Montando seu .mcaddon, aguarde...';
        const zip = await JSZip.loadAsync(baseInput.files[0]);

        const allPaths = Object.keys(zip.files);
        const rpPrefix = allPaths.find(p => p.toLowerCase().includes('rp/'))?.split('/')[0] || 'Jukeblock_RP_RP';
        const bpPrefix = allPaths.find(p => !p.toLowerCase().includes('rp/') && p.includes('/'))?.split('/')[0] || 'Jukeblock_BP';

        // Remove áudios e letras antigas
        allPaths.forEach(p => {
          if (p.startsWith(`${rpPrefix}/sounds/songs/`) && !p.endsWith('/')) zip.remove(p);
          if (p.startsWith(`${bpPrefix}/scripts/lyrics/`) && !p.endsWith('/')) zip.remove(p);
        });

        const soundDefs = { format_version: "1.14.0", sound_definitions: {} };
        let imports = '';
        const slots = [];

        tracks.forEach((t, i) => {
          const num = String(i + 1).padStart(2, '0');
          const key = `song_${num}`;

          zip.file(`${rpPrefix}/sounds/songs/${key}.ogg`, t.file);
          soundDefs.sound_definitions[`jukeblock.song.${key}`] = {
            category: "ui",
            sounds: [{ name: `sounds/songs/${key}`, load_on_low_memory: true, stream: true }]
          };

          const js = `export default {\n  title: ${JSON.stringify(t.title)},\n  artist: ${JSON.stringify(t.artist)},\n  duration: ${t.duration},\n  cover: false,\n  events: []\n};\n`;
          zip.file(`${bpPrefix}/scripts/lyrics/${key}.js`, js);

          imports += `import lyrics_${num} from "./lyrics/${key}.js";\n`;
          slots.push(`lyrics_${num}`);
        });

        zip.file(`${rpPrefix}/sounds/sound_definitions.json`, JSON.stringify(soundDefs, null, 2));

        const indexJs = `${imports}\nconst SLOTS = [${slots.join(', ')}];\nexport const DEFAULT_COVER = "textures/jukeblock/covers/default";\n\nexport const SONG_LIST = SLOTS.map((file, index) => {\n  const number = String(index + 1).padStart(2, "0");\n  const events = Array.isArray(file?.events) ? file.events : [];\n  const title = typeof file?.title === "string" ? file.title.trim() : "";\n  const artist = typeof file?.artist === "string" ? file.artist.trim() : "";\n  const hasCover = Boolean(file?.cover);\n  let duration = Number(file?.duration);\n  if (!Number.isFinite(duration) || duration <= 0) {\n    const last = events.reduce((max, e) => Math.max(max, Number(e?.time) || 0), 0);\n    duration = last > 0 ? Math.ceil(last) + 60 : 600;\n  }\n  return {\n    key: \`song_\${number}\`,\n    id: \`jukeblock.song.song_\${number}\`,\n    title: title || \`Música \${number}\`,\n    artist,\n    cover: hasCover ? \`textures/jukeblock/covers/song_\${number}\` : DEFAULT_COVER,\n    duration,\n    lyrics: events.length > 0 ? file : null,\n    used: Boolean(title) || events.length > 0,\n  };\n}).filter(song => song.used);\n`;

        zip.file(`${bpPrefix}/scripts/songs_index.js`, indexJs);

        const blob = await zip.generateAsync({ type: 'blob' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = 'Jukeblock_50Plus.mcaddon';
        a.click();
        status.textContent = 'Pronto! Toque no arquivo baixado para abrir no Minecraft.';
      } catch (err) {
        status.textContent = 'Erro: ' + err.message;
      } finally {
        buildBtn.disabled = false;
      }
    });
  </script>
</body>
</html>
