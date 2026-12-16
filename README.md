# Genie-dark<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DarkGenie AI - Criador de Vídeos Dark</title>
  <script src="https://tailwindcss.com"></script>
</head>
<body class="bg-zinc-950 text-zinc-100 min-h-screen flex flex-col items-center justify-center p-6">

  <div class="max-w-xl w-full bg-zinc-900 border border-zinc-800 rounded-2xl p-8 shadow-2xl">
    <div class="mb-6">
      <span class="text-xs font-semibold uppercase tracking-wider text-purple-400 bg-purple-950/60 px-3 py-1 rounded-full">DarkGenie Studio</span>
      <h1 class="text-3xl font-bold mt-3">Criador de Vídeos Dark</h1>
      <p class="text-zinc-400 text-sm mt-1">Digite uma ideia e gere roteiro, voz grave, cenas e o vídeo vertical pronto.</p>
    </div>

    <div class="space-y-4">
      <div>
        <label class="block text-sm font-medium text-zinc-300 mb-1">Tema ou História do Vídeo</label>
        <textarea id="tema" rows="3" placeholder="Ex: 3 mistérios do fundo do oceano que a ciência ainda não explicou..."
          class="w-full bg-zinc-950 border border-zinc-800 rounded-xl p-3 text-sm focus:outline-none focus:border-purple-500"></textarea>
      </div>

      <div>
        <label class="block text-sm font-medium text-zinc-300 mb-1">Estilo Visual</label>
        <select id="estilo" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl p-3 text-sm focus:outline-none focus:border-purple-500">
          <option value="cinematográfico, sombrio, ultra realista, iluminação dramática">Cinematográfico & Sombrio</option>
          <option value="pintura a óleo clássica, estilo histórico, dramático">Histórico / Pintura Clássica</option>
          <option value="cyberpunk neon, futurista, atmosfera densa">Cyberpunk / Futurista</option>
          <option value="terror psicológico, neblina, estilo filme de suspense">Terror / Mistério</option>
        </select>
      </div>

      <button id="btnGerar" onclick="simularOuGerar()"
        class="w-full bg-purple-600 hover:bg-purple-500 transition font-semibold py-3.5 rounded-xl shadow-lg shadow-purple-900/30 cursor-pointer">
        Gerar Vídeo Agora
      </button>
    </div>

    <!-- Barra de Carregamento -->
    <div id="loading" class="hidden mt-6 text-center space-y-2">
      <div class="animate-spin rounded-full h-8 w-8 border-b-2 border-purple-500 mx-auto"></div>
      <p class="text-sm text-zinc-300 font-medium">Criando roteiro, gerando voz e renderizando cenas...</p>
      <p class="text-xs text-zinc-500">Modo de pré-visualização da interface.</p>
    </div>

    <!-- Aviso de Pré-visualização -->
    <div id="avisoLocal" class="hidden mt-6 p-4 bg-zinc-950 border border-purple-800/50 rounded-xl text-sm text-zinc-300">
      <p class="font-semibold text-purple-400 mb-1">Tela funcionando!</p>
      <p>Como você abriu o arquivo direto no navegador, a interface já está ativa. Para o botão gerar o vídeo real, basta rodar o servidor <code>app.py</code> ou subir no Render.</p>
    </div>
  </div>

  <script>
    async function simularOuGerar() {
      const tema = document.getElementById('tema').value.trim();
      if (!tema) return alert("Digite um tema primeiro!");

      const btn = document.getElementById('btnGerar');
      const loading = document.getElementById('loading');
      const aviso = document.getElementById('avisoLocal');

      btn.disabled = true;
      btn.classList.add('opacity-50');
      loading.classList.remove('hidden');
      aviso.classList.add('hidden');

      setTimeout(() => {
        btn.disabled = false;
        btn.classList.remove('opacity-50');
        loading.classList.add('hidden');
        aviso.classList.remove('hidden');
      }, 2000);
    }
  </script>
</body>
</html>
