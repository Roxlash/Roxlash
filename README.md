<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Raul Guimarães de Azevedo | Portfólio</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts (Inter + JetBrains Mono) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        darkBg: '#0b0f19',
                        darkCard: '#111827',
                        darkBorder: '#1f2937',
                        accentBlue: '#3b82f6',
                        accentCyan: '#06b6d4',
                        accentPurple: '#8b5cf6'
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Glowing & Gradient Effects */
        .glow-effect {
            box-shadow: 0 0 25px -5px rgba(59, 130, 246, 0.25);
        }
        .text-gradient {
            background: linear-gradient(135deg, #60a5fa 0%, #a78bfa 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .bg-gradient-tech {
            background: linear-gradient(135deg, rgba(59, 130, 246, 0.1) 0%, rgba(139, 92, 246, 0.1) 100%);
        }
        .glass-card {
            background: rgba(17, 24, 39, 0.7);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
    </style>
</head>
<body class="bg-darkBg text-slate-300 font-sans antialiased selection:bg-accentBlue selection:text-white">

    <!-- Header / Navbar -->
    <header class="fixed top-0 left-0 w-full z-50 glass-card border-b border-gray-800/50">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            <a href="#home" class="text-xl font-bold font-mono tracking-wider text-white hover:text-accentBlue transition-colors">
                &lt;<span class="text-gradient">Raul.Dev</span> /&gt;
            </a>

            <!-- Desktop Navigation -->
            <nav class="hidden md:flex items-center space-x-8 text-sm font-medium">
                <a href="#sobre" class="hover:text-accentBlue transition-colors">Sobre Mim</a>
                <a href="#formacao" class="hover:text-accentBlue transition-colors">Formação</a>
                <a href="#tecnologias" class="hover:text-accentBlue transition-colors">Habilidades</a>
                <a href="#projetos" class="hover:text-accentBlue transition-colors">Projetos</a>
                <a href="#contato" class="px-4 py-2 rounded-lg bg-blue-600/20 text-blue-400 border border-blue-500/30 hover:bg-blue-600 hover:text-white transition-all shadow-lg hover:shadow-blue-500/20">
                    Fale Comigo
                </a>
            </nav>

            <!-- Mobile Menu Button -->
            <button id="menu-btn" class="md:hidden text-gray-400 hover:text-white focus:outline-none p-2" aria-label="Abrir Menu">
                <i class="fas fa-bars text-2xl"></i>
            </button>
        </div>

        <!-- Mobile Navigation Drawer -->
        <div id="mobile-menu" class="hidden md:hidden border-b border-gray-800 bg-darkCard/95 px-4 pt-2 pb-6 space-y-3">
            <a href="#sobre" class="mobile-link block px-3 py-2 rounded-md hover:bg-gray-800 text-base font-medium">Sobre Mim</a>
            <a href="#formacao" class="mobile-link block px-3 py-2 rounded-md hover:bg-gray-800 text-base font-medium">Formação</a>
            <a href="#tecnologias" class="mobile-link block px-3 py-2 rounded-md hover:bg-gray-800 text-base font-medium">Habilidades</a>
            <a href="#projetos" class="mobile-link block px-3 py-2 rounded-md hover:bg-gray-800 text-base font-medium">Projetos</a>
            <a href="#contato" class="mobile-link block px-3 py-2 rounded-md bg-blue-600 text-white text-center font-medium mt-4">Fale Comigo</a>
        </div>
    </header>

    <main class="pt-20">

        <!-- Hero Section -->
        <section id="home" class="min-h-[85vh] flex items-center justify-center relative overflow-hidden px-4 sm:px-6 lg:px-8">
            <!-- Background Decorative Glows -->
            <div class="absolute top-1/4 left-10 w-72 h-72 bg-blue-600/10 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute bottom-10 right-10 w-96 h-96 bg-purple-600/10 rounded-full blur-3xl pointer-events-none"></div>

            <div class="max-w-4xl mx-auto text-center z-10 py-12">
                <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-blue-500/10 border border-blue-500/20 text-blue-400 text-xs sm:text-sm font-mono mb-6">
                    <span class="w-2 h-2 rounded-full bg-blue-400 animate-pulse"></span>
                    <span>Estudante de Ciência da Computação</span>
                </div>

                <h1 class="text-4xl sm:text-6xl lg:text-7xl font-extrabold text-white tracking-tight mb-6">
                    Olá, eu sou <br class="sm:hidden" />
                    <span class="text-gradient">Raul Guimarães</span>
                </h1>

                <p class="text-lg sm:text-xl text-gray-400 max-w-2xl mx-auto mb-10 leading-relaxed">
                    Desenvolvedor em formação apaixonado por criar soluções lógicas, bancos de dados eficientes e aplicações web interativas com código limpo.
                </p>

                <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                    <a href="#projetos" class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-gradient-to-r from-blue-600 to-indigo-600 text-white font-semibold shadow-lg hover:shadow-blue-500/25 hover:scale-[1.02] transition-all text-center">
                        Ver Projetos <i class="fas fa-arrow-right ml-2 text-sm"></i>
                    </a>
                    <a href="#contato" class="w-full sm:w-auto px-8 py-3.5 rounded-xl border border-gray-700 bg-gray-900/50 hover:bg-gray-800 text-gray-300 font-semibold transition-all text-center">
                        Contato
                    </a>
                </div>

                <!-- Quick Tech Stack Badges -->
                <div class="mt-16 pt-8 border-t border-gray-800/80 flex flex-wrap justify-center items-center gap-6 text-gray-400 font-mono text-sm">
                    <span class="flex items-center gap-2"><i class="fab fa-python text-blue-400"></i> Python</span>
                    <span class="flex items-center gap-2"><i class="fas fa-code text-indigo-400"></i> Linguagem C</span>
                    <span class="flex items-center gap-2"><i class="fab fa-js text-yellow-400"></i> JavaScript</span>
                    <span class="flex items-center gap-2"><i class="fas fa-database text-cyan-400"></i> SQL / Banco de Dados</span>
                </div>
            </div>
        </section>

        <!-- Sobre Mim Section -->
        <section id="sobre" class="py-20 bg-gray-950/50 border-t border-gray-800/50">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-16">
                    <h2 class="text-3xl sm:text-4xl font-bold text-white mb-3">Sobre Mim</h2>
                    <div class="w-16 h-1 bg-gradient-to-r from-blue-500 to-purple-500 mx-auto rounded-full"></div>
                </div>

                <div class="grid md:grid-cols-12 gap-8 items-center">
                    <!-- Terminal Window Visual -->
                    <div class="md:col-span-7 glass-card rounded-2xl overflow-hidden border border-gray-800 shadow-2xl">
                        <div class="bg-gray-900 px-4 py-3 border-b border-gray-800 flex items-center space-x-2">
                            <div class="w-3 h-3 rounded-full bg-red-500/80"></div>
                            <div class="w-3 h-3 rounded-full bg-yellow-500/80"></div>
                            <div class="w-3 h-3 rounded-full bg-green-500/80"></div>
                            <span class="text-xs font-mono text-gray-500 ml-2">raul_perfil.json</span>
                        </div>
                        <div class="p-6 font-mono text-sm leading-relaxed overflow-x-auto text-gray-300">
                            <span class="text-purple-400">const</span> <span class="text-blue-400">desenvolvedor</span> = {<br>
                            &nbsp;&nbsp;<span class="text-indigo-300">nome</span>: <span class="text-green-400">'Raul Guimarães de Azevedo'</span>,<br>
                            &nbsp;&nbsp;<span class="text-indigo-300">foco</span>: <span class="text-green-400">'Desenvolvimento de Software & Web'</span>,<br>
                            &nbsp;&nbsp;<span class="text-indigo-300">instituicao</span>: <span class="text-green-400">'CEUNSP'</span>,<br>
                            &nbsp;&nbsp;<span class="text-indigo-300">especializacaoExtra</span>: <span class="text-green-400">'EBAC'</span>,<br>
                            &nbsp;&nbsp;<span class="text-indigo-300">interesses</span>: [<br>
                            &nbsp;&nbsp;&nbsp;&nbsp;<span class="text-green-400">'Estrutura de Dados'</span>,<br>
                            &nbsp;&nbsp;&nbsp;&nbsp;<span class="text-green-400">'Modelagem de Banco de Dados'</span>,<br>
                            &nbsp;&nbsp;&nbsp;&nbsp;<span class="text-green-400">'Aplicações Web Modernas'</span><br>
                            &nbsp;&nbsp;]<br>
                            };
                        </div>
                    </div>

                    <!-- Description -->
                    <div class="md:col-span-5 space-y-4">
                        <h3 class="text-2xl font-bold text-white">Construindo bases sólidas em tecnologia</h3>
                        <p class="text-gray-400 leading-relaxed">
                            Sou estudante do curso superior de **Ciência da Computação**, focado em dominar os fundamentos do desenvolvimento de software e aplicá-los em cenários práticos do dia a dia.
                        </p>
                        <p class="text-gray-400 leading-relaxed">
                            Complemento minha graduação acadêmica com treinamentos práticos de alto nível, buscando estar sempre alinhado às demandas do mercado moderno de desenvolvimento web e programação.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Formação Acadêmica & Cursos -->
        <section id="formacao" class="py-20">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-16">
                    <h2 class="text-3xl sm:text-4xl font-bold text-white mb-3">Formação & Educação</h2>
                    <p class="text-gray-400">Minha jornada acadêmica e cursos complementares</p>
                    <div class="w-16 h-1 bg-gradient-to-r from-blue-500 to-purple-500 mx-auto rounded-full mt-3"></div>
                </div>

                <div class="grid md:grid-cols-2 gap-8">
                    <!-- CEUNSP Card -->
                    <div class="glass-card p-8 rounded-2xl border border-gray-800 hover:border-blue-500/50 transition-all hover:-translate-y-1">
                        <div class="w-12 h-12 rounded-xl bg-blue-600/20 text-blue-400 flex items-center justify-center text-2xl mb-6">
                            <i class="fas fa-graduation-cap"></i>
                        </div>
                        <span class="text-xs font-mono text-blue-400 uppercase tracking-widest font-semibold">Graduação Superior</span>
                        <h3 class="text-xl font-bold text-white mt-1 mb-2">Ciência da Computação</h3>
                        <h4 class="text-md font-medium text-purple-400 mb-4">CEUNSP - Centro Universitário Nossa Senhora do Patrocínio</h4>
                        <p class="text-gray-400 text-sm leading-relaxed">
                            Formação bacharelado com foco em algoritmos, lógica avançada, engenharia de software, redes e bancos de dados. Base para solução de problemas complexos.
                        </p>
                    </div>

                    <!-- EBAC Card -->
                    <div class="glass-card p-8 rounded-2xl border border-gray-800 hover:border-purple-500/50 transition-all hover:-translate-y-1">
                        <div class="w-12 h-12 rounded-xl bg-purple-600/20 text-purple-400 flex items-center justify-center text-2xl mb-6">
                            <i class="fas fa-certificate"></i>
                        </div>
                        <span class="text-xs font-mono text-purple-400 uppercase tracking-widest font-semibold">Curso Profissionalizante</span>
                        <h3 class="text-xl font-bold text-white mt-1 mb-2">Desenvolvimento & Programação</h3>
                        <h4 class="text-md font-medium text-blue-400 mb-4">EBAC - Escola Britânica de Artes Criativas e Tecnologia</h4>
                        <p class="text-gray-400 text-sm leading-relaxed">
                            Aprimoramento prático em tecnologias de mercado, boas práticas de codificação, ferramentas de controle de versão e metodologias ágeis de desenvolvimento.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Tecnologias e Habilidades -->
        <section id="tecnologias" class="py-20 bg-gray-950/50 border-t border-gray-800/50">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-16">
                    <h2 class="text-3xl sm:text-4xl font-bold text-white mb-3">Tecnologias & Habilidades</h2>
                    <p class="text-gray-400">Linguagens e ferramentas estudadas e aplicadas</p>
                    <div class="w-16 h-1 bg-gradient-to-r from-blue-500 to-purple-500 mx-auto rounded-full mt-3"></div>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-6">
                    
                    <!-- Python -->
                    <div class="glass-card p-6 rounded-2xl text-center border border-gray-800 hover:border-blue-500/60 transition-all hover:-translate-y-2 group">
                        <div class="text-4xl text-blue-400 mb-4 group-hover:scale-110 transition-transform">
                            <i class="fab fa-python"></i>
                        </div>
                        <h3 class="text-white font-bold text-lg mb-1">Python</h3>
                        <p class="text-xs text-gray-400 font-mono">Lógica & Automação</p>
                    </div>

                    <!-- Linguagem C -->
                    <div class="glass-card p-6 rounded-2xl text-center border border-gray-800 hover:border-indigo-500/60 transition-all hover:-translate-y-2 group">
                        <div class="text-4xl text-indigo-400 mb-4 group-hover:scale-110 transition-transform">
                            <i class="fas fa-code"></i>
                        </div>
                        <h3 class="text-white font-bold text-lg mb-1">Linguagem C</h3>
                        <p class="text-xs text-gray-400 font-mono">Estrutura de Dados</p>
                    </div>

                    <!-- HTML5 -->
                    <div class="glass-card p-6 rounded-2xl text-center border border-gray-800 hover:border-orange-500/60 transition-all hover:-translate-y-2 group">
                        <div class="text-4xl text-orange-400 mb-4 group-hover:scale-110 transition-transform">
                            <i class="fab fa-html5"></i>
                        </div>
                        <h3 class="text-white font-bold text-lg mb-1">HTML5</h3>
                        <p class="text-xs text-gray-400 font-mono">Estruturação Web</p>
                    </div>

                    <!-- CSS3 -->
                    <div class="glass-card p-6 rounded-2xl text-center border border-gray-800 hover:border-blue-500/60 transition-all hover:-translate-y-2 group">
                        <div class="text-4xl text-blue-500 mb-4 group-hover:scale-110 transition-transform">
                            <i class="fab fa-css3-alt"></i>
                        </div>
                        <h3 class="text-white font-bold text-lg mb-1">CSS3</h3>
                        <p class="text-xs text-gray-400 font-mono">Estilização & Layout</p>
                    </div>

                    <!-- JavaScript -->
                    <div class="glass-card p-6 rounded-2xl text-center border border-gray-800 hover:border-yellow-500/60 transition-all hover:-translate-y-2 group">
                        <div class="text-4xl text-yellow-400 mb-4 group-hover:scale-110 transition-transform">
                            <i class="fab fa-js-square"></i>
                        </div>
                        <h3 class="text-white font-bold text-lg mb-1">JavaScript</h3>
                        <p class="text-xs text-gray-400 font-mono">Interatividade Web</p>
                    </div>

                    <!-- Banco de Dados -->
                    <div class="glass-card p-6 rounded-2xl text-center border border-gray-800 hover:border-cyan-500/60 transition-all hover:-translate-y-2 group">
                        <div class="text-4xl text-cyan-400 mb-4 group-hover:scale-110 transition-transform">
                            <i class="fas fa-database"></i>
                        </div>
                        <h3 class="text-white font-bold text-lg mb-1">SQL / BD</h3>
                        <p class="text-xs text-gray-400 font-mono">Modelagem & Dados</p>
                    </div>

                </div>
            </div>
        </section>

        <!-- Projetos Destacados -->
        <section id="projetos" class="py-20">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-16">
                    <h2 class="text-3xl sm:text-4xl font-bold text-white mb-3">Projetos em Destaque</h2>
                    <p class="text-gray-400">Alguns trabalhos práticos desenvolvidos durante meus estudos</p>
                    <div class="w-16 h-1 bg-gradient-to-r from-blue-500 to-purple-500 mx-auto rounded-full mt-3"></div>
                </div>

                <div class="grid md:grid-cols-3 gap-8">
                    <!-- Projeto 1 -->
                    <div class="glass-card rounded-2xl overflow-hidden border border-gray-800 flex flex-col justify-between hover:border-gray-700 transition-all">
                        <div class="p-6">
                            <div class="flex justify-between items-center mb-4">
                                <span class="text-xs font-mono text-blue-400 bg-blue-500/10 px-2.5 py-1 rounded-md border border-blue-500/20">Python</span>
                                <i class="fas fa-folder text-gray-600 text-xl"></i>
                            </div>
                            <h3 class="text-xl font-bold text-white mb-2">Sistema de Gestão & Automação</h3>
                            <p class="text-gray-400 text-sm leading-relaxed mb-4">
                                Aplicação desenvolvida em Python para manipulação de arquivos de dados, relatórios automatizados e rotinas administrativas.
                            </p>
                        </div>
                        <div class="p-6 border-t border-gray-800/60 flex items-center justify-between text-xs font-mono text-gray-400">
                            <span>Python / Logic</span>
                            <a href="#" class="text-blue-400 hover:text-white transition-colors flex items-center gap-1">
                                Código <i class="fas fa-external-link-alt text-[10px]"></i>
                            </a>
                        </div>
                    </div>

                    <!-- Projeto 2 -->
                    <div class="glass-card rounded-2xl overflow-hidden border border-gray-800 flex flex-col justify-between hover:border-gray-700 transition-all">
                        <div class="p-6">
                            <div class="flex justify-between items-center mb-4">
                                <span class="text-xs font-mono text-yellow-400 bg-yellow-500/10 px-2.5 py-1 rounded-md border border-yellow-500/20">Web App</span>
                                <i class="fas fa-folder text-gray-600 text-xl"></i>
                            </div>
                            <h3 class="text-xl font-bold text-white mb-2">Plataforma Web Interativa</h3>
                            <p class="text-gray-400 text-sm leading-relaxed mb-4">
                                Interface moderna construída utilizando HTML5, CSS3 avançado e manipulação dinâmica do DOM através de JavaScript.
                            </p>
                        </div>
                        <div class="p-6 border-t border-gray-800/60 flex items-center justify-between text-xs font-mono text-gray-400">
                            <span>HTML / CSS / JS</span>
                            <a href="#" class="text-blue-400 hover:text-white transition-colors flex items-center gap-1">
                                Código <i class="fas fa-external-link-alt text-[10px]"></i>
                            </a>
                        </div>
                    </div>

                    <!-- Projeto 3 -->
                    <div class="glass-card rounded-2xl overflow-hidden border border-gray-800 flex flex-col justify-between hover:border-gray-700 transition-all">
                        <div class="p-6">
                            <div class="flex justify-between items-center mb-4">
                                <span class="text-xs font-mono text-cyan-400 bg-cyan-500/10 px-2.5 py-1 rounded-md border border-cyan-500/20">SQL & C</span>
                                <i class="fas fa-folder text-gray-600 text-xl"></i>
                            </div>
                            <h3 class="text-xl font-bold text-white mb-2">Modelagem de Banco de Dados</h3>
                            <p class="text-gray-400 text-sm leading-relaxed mb-4">
                                Modelagem relacional e estruturação de banco de dados para consultas otimizadas integradas a scripts em C/Python.
                            </p>
                        </div>
                        <div class="p-6 border-t border-gray-800/60 flex items-center justify-between text-xs font-mono text-gray-400">
                            <span>SQL / Relacional</span>
                            <a href="#" class="text-blue-400 hover:text-white transition-colors flex items-center gap-1">
                                Código <i class="fas fa-external-link-alt text-[10px]"></i>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contato / Redes -->
        <section id="contato" class="py-20 bg-gray-950 border-t border-gray-800/50">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h2 class="text-3xl sm:text-4xl font-bold text-white mb-4">Vamos Conectar?</h2>
                <p class="text-gray-400 max-w-xl mx-auto mb-10">
                    Estou sempre aberto a novas oportunidades de aprendizado, estágios, projetos colaborativos e networking na área de tecnologia.
                </p>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 mb-12">
                    <!-- Email Card -->
                    <a href="mailto:raulguimaraes.contato@gmail.com" class="glass-card p-6 rounded-xl border border-gray-800 hover:border-blue-500/50 transition-all flex flex-col items-center group">
                        <div class="w-12 h-12 rounded-full bg-blue-600/10 text-blue-400 flex items-center justify-center text-xl mb-3 group-hover:scale-110 transition-transform">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <span class="text-sm font-semibold text-white">Email</span>
                        <span class="text-xs text-gray-400 mt-1">raulguimaraes.contato@gmail.com</span>
                    </a>

                    <!-- GitHub Card -->
                    <a href="https://github.com/Roxlash" target="_blank" rel="noopener noreferrer" class="glass-card p-6 rounded-xl border border-gray-800 hover:border-purple-500/50 transition-all flex flex-col items-center group">
                        <div class="w-12 h-12 rounded-full bg-purple-600/10 text-purple-400 flex items-center justify-center text-xl mb-3 group-hover:scale-110 transition-transform">
                            <i class="fab fa-github"></i>
                        </div>
                        <span class="text-sm font-semibold text-white">GitHub</span>
                        <span class="text-xs text-gray-400 mt-1">/Raul Guimarães de Azevedo</span>
                    </a>

                    <!-- LinkedIn Card -->
                    <a href="https://www.linkedin.com/in/raulguimaraesdeazevedo/" target="_blank" rel="noopener noreferrer" class="glass-card p-6 rounded-xl border border-gray-800 hover:border-cyan-500/50 transition-all flex flex-col items-center group">
                        <div class="w-12 h-12 rounded-full bg-cyan-600/10 text-cyan-400 flex items-center justify-center text-xl mb-3 group-hover:scale-110 transition-transform">
                            <i class="fab fa-linkedin-in"></i>
                        </div>
                        <span class="text-sm font-semibold text-white">LinkedIn</span>
                        <span class="text-xs text-gray-400 mt-1">/in/raulguimaraesdeazevedo</span>
                    </a>
                </div>

                <div class="inline-block p-6 glass-card rounded-2xl border border-gray-800 w-full max-w-lg text-left">
                    <form onsubmit="handleFormSubmit(event)" class="space-y-4">
                        <div>
                            <label class="block text-xs font-mono text-gray-400 mb-1">SEU NOME</label>
                            <input type="text" required placeholder="Digite seu nome" class="w-full px-4 py-2.5 rounded-lg bg-gray-900 border border-gray-800 text-white focus:outline-none focus:border-blue-500 text-sm transition-colors">
                        </div>
                        <div>
                            <label class="block text-xs font-mono text-gray-400 mb-1">MENSAGEM</label>
                            <textarea rows="4" required placeholder="Escreva sua mensagem..." class="w-full px-4 py-2.5 rounded-lg bg-gray-900 border border-gray-800 text-white focus:outline-none focus:border-blue-500 text-sm transition-colors"></textarea>
                        </div>
                        <button type="submit" class="w-full py-3 rounded-lg bg-blue-600 hover:bg-blue-500 text-white font-semibold transition-colors text-sm shadow-lg shadow-blue-600/20">
                            Enviar Mensagem
                        </button>
                    </form>
                    <div id="form-feedback" class="hidden mt-3 p-3 bg-green-500/20 border border-green-500/40 text-green-300 text-center rounded-lg text-xs font-mono">
                        Mensagem enviada com sucesso!
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="py-8 border-t border-gray-800/80 text-center text-xs text-gray-500 font-mono">
        <p>&copy; <span id="year"></span> Raul Guimarães de Azevedo. Todos os direitos reservados.</p>
        <p class="mt-1">CEUNSP &bull; EBAC</p>
    </footer>

    <!-- Interatividade JavaScript -->
    <script>
        // Set dynamic current year in footer
        document.getElementById('year').textContent = new Date().getFullYear();

        // Mobile Menu Toggle Logic
        const menuBtn = document.getElementById('menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        const mobileLinks = document.querySelectorAll('.mobile-link');

        menuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        mobileLinks.forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });

        // Contact Form Feedback Handler
        function handleFormSubmit(event) {
            event.preventDefault();
            const feedback = document.getElementById('form-feedback');
            feedback.classList.remove('hidden');
            event.target.reset();
            setTimeout(() => {
                feedback.classList.add('hidden');
            }, 4000);
        }
    </script>
</body>
</html>
