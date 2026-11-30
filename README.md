<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NATECH Soluções em T.I. | Sites, Sistemas e Suporte Técnico</title>
  <link rel="icon" type="image/jpeg" href="favicon.jpg" />
  <meta name="description" content="Desenvolvimento de sites, landing pages, sistemas web sob medida e suporte técnico especializado em manutenção de computadores." />
  
  <!-- Tailwind CSS via CDN -->
  <script src="https://tailwindcss.com"></script>
  
  <!-- Fontes Google: Inter e Roboto Slab -->
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Roboto+Slab:wght@600;700&display=swap" rel="stylesheet">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            natech: {
              dark: '#083358',     // Azul profundo do fundo do logo
              medium: '#0d477a',   // Variação para hover e cards
              cyan: '#38bdf8',     // Azul claro dos olhos do robô
              heart: '#ef4444',    // Vermelho do coração do robô
            }
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            slab: ['Roboto Slab', 'serif'],
          }
        }
      }
    }
  </script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased">

  <!-- CABEÇALHO / NAVBAR -->
  <header class="bg-natech-dark text-white sticky top-0 z-50 shadow-md border-b border-white/10">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
      <!-- Logo -->
      <a href="#" class="flex items-center gap-3 group">
        <img src="logo-natech.jpg" alt="Logo Natech Soluções em T.I." class="h-12 w-auto object-contain rounded" />
        <div>
          <span class="font-slab text-xl tracking-wider font-bold block leading-none">NATECH</span>
          <span class="text-[11px] tracking-[0.2em] text-sky-300 uppercase">Soluções em T.I.</span>
        </div>
      </a>

      <!-- Links de Navegação (Desktop) -->
      <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-200">
        <a href="#servicos" class="hover:text-sky-300 transition">Serviços</a>
        <a href="#projetos" class="hover:text-sky-300 transition">Portfólio</a>
        <a href="#sobre" class="hover:text-sky-300 transition">Sobre</a>
        <a href="#contato" class="bg-sky-500 hover:bg-sky-400 text-natech-dark font-semibold px-5 py-2.5 rounded-lg transition shadow-sm">
          Solicitar Orçamento
        </a>
      </nav>

      <!-- Botão Mobile -->
      <a href="#contato" class="md:hidden bg-sky-500 text-natech-dark text-xs font-bold px-3.5 py-2 rounded-lg">
        Contato
      </a>
    </div>
  </header>

  <!-- HERO SECTION (PRIMEIRA DOBRA) -->
  <section class="bg-natech-dark text-white py-20 lg:py-28 relative overflow-hidden">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-12 gap-12 items-center">
      
      <!-- Texto Principal -->
      <div class="lg:col-span-7 space-y-6">
        <div class="inline-flex items-center gap-2 bg-white/10 border border-white/15 px-3.5 py-1.5 rounded-full text-xs font-medium text-sky-300">
          <span class="w-2 h-2 rounded-full bg-natech-heart animate-pulse"></span>
          Atendimento próximo, ágil e sem complicação
        </div>
        
        <h1 class="font-slab text-3xl sm:text-4xl lg:text-5xl font-bold leading-tight">
          Tecnologia simples e eficiente para impulsionar o seu negócio.
        </h1>
        
        <p class="text-slate-300 text-base sm:text-lg max-w-2xl leading-relaxed">
          Da criação do seu site profissional ao desenvolvimento de sistemas de controle e manutenção de computadores. Cuidamos da parte técnica para você focar no que faz de melhor.
        </p>

        <div class="flex flex-wrap gap-4 pt-2">
          <a href="https://wa.me." target="_blank"
             class="bg-sky-500 hover:bg-sky-400 text-natech-dark font-bold px-6 py-3.5 rounded-lg transition shadow-lg inline-flex items-center gap-2">
            Falar no WhatsApp
          </a>
          <a href="#servicos"
             class="bg-white/10 hover:bg-white/20 text-white font-medium px-6 py-3.5 rounded-lg border border-white/20 transition">
            Conhecer Serviços
          </a>
        </div>
      </div>

      <!-- Destaque Visual / Mascote -->
      <div class="lg:col-span-5 flex justify-center">
        <div class="bg-natech-medium/60 border border-white/15 p-8 rounded-2xl shadow-2xl text-center max-w-sm w-full">
          <img src="logo-natech.jpg" alt="Mascote Natech" class="w-56 h-auto mx-auto mb-4 rounded-lg" />
          <p class="text-sm text-sky-200 font-medium">
            Soluções digitais sob medida e suporte técnico de confiança.
          </p>
        </div>
      </div>

    </div>
  </section>

  <!-- SEÇÃO DE SERVIÇOS -->
  <section id="servicos" class="py-20 bg-white">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-16">
        <span class="text-sky-600 font-semibold text-sm uppercase tracking-wider">O que fazemos</span>
        <h2 class="font-slab text-3xl font-bold text-natech-dark mt-2">Soluções completas em T.I.</h2>
        <p class="text-slate-600 mt-3">
          Serviços pensados para pequenas empresas, comércios locais, escolas e profissionais autônomos.
        </p>
      </div>

      <!-- Grid com os 3 Serviços -->
      <div class="grid md:grid-cols-3 gap-8">
        
        <!-- Card 1: Criação de Sites e Landing Pages -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-8 hover:shadow-lg hover:border-sky-400 transition flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 bg-natech-dark text-sky-400 rounded-xl flex items-center justify-center mb-6">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9" />
              </svg>
            </div>
            <h3 class="font-slab text-xl font-bold text-natech-dark mb-3">Criação de Sites e Landing Pages</h3>
            <p class="text-slate-600 text-sm leading-relaxed mb-4">
              Páginas rápidas, modernas e adaptadas para celular que apresentam seu negócio e transformam visitantes em contatos no WhatsApp.
            </p>
          </div>
          <ul class="text-xs text-slate-500 space-y-2 border-t border-slate-200 pt-4">
            <li>• Sites institucionais e portfólios</li>
            <li>• Páginas de captura e divulgação</li>
            <li>• Design responsivo (celular e PC)</li>
          </ul>
        </div>

        <!-- Card 2: Sistemas Web Sob Medida -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-8 hover:shadow-lg hover:border-sky-400 transition flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 bg-natech-dark text-sky-400 rounded-xl flex items-center justify-center mb-6">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
              </svg>
            </div>
            <h3 class="font-slab text-xl font-bold text-natech-dark mb-3">Sistemas Web Sob Medida</h3>
            <p class="text-slate-600 text-sm leading-relaxed mb-4">
              Substitua controles manuais em papel ou planilhas confusas por sistemas online simples, organizados e acessíveis de qualquer lugar.
            </p>
          </div>
          <ul class="text-xs text-slate-500 space-y-2 border-t border-slate-200 pt-4">
            <li>• Controle de estoque e equipamentos</li>
            <li>• Gestão de empréstimos e cadastros</li>
            <li>• Painéis administrativos intuitivos</li>
          </ul>
        </div>

        <!-- Card 3: Suporte e Manutenção de PCs -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-8 hover:shadow-lg hover:border-sky-400 transition flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 bg-natech-dark text-sky-400 rounded-xl flex items-center justify-center mb-6">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
            </div>
            <h3 class="font-slab text-xl font-bold text-natech-dark mb-3">Suporte e Manutenção de PCs</h3>
            <p class="text-slate-600 text-sm leading-relaxed mb-4">
              Diagnóstico completo e manutenção preventiva ou corretiva para deixar seus computadores e notebooks rápidos e seguros novamente.
            </p>
          </div>
          <ul class="text-xs text-slate-500 space-y-2 border-t border-slate-200 pt-4">
            <li>• Formatação, backup e otimização</li>
            <li>• Limpeza interna e troca de pasta térmica</li>
            <li>• Instalação de programas e upgrades (SSD/RAM)</li>
          </ul>
        </div>

      </div>
    </div>
  </section>

  <!-- SEÇÃO DE PROJETOS / PORTFÓLIO -->
  <section id="projetos" class="py-20 bg-slate-100 border-t border-slate-200">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
