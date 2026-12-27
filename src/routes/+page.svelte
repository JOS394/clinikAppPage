<script lang="ts">
	let menuOpen = $state(false);
	let scrolled = $state(false);
	let counterDone = $state(false);
	let count = $state(0);
	let countEl = $state<HTMLElement | null>(null);
	let activeTab = $state('expediente');
	let activeConsultaTab = $state<'consulta' | 'soap' | 'vitales' | 'archivos'>('consulta');
	let activeRxTemplate = $state<'moderna' | 'clasica' | 'minimalista'>('moderna');
	let billingPeriod = $state<'mensual' | 'anual'>('mensual');

	const mockUrls: Record<string, string> = {
		expediente: 'panel.clinikapp.app/consultas/atender',
		agenda: 'panel.clinikapp.app/citas',
		recetas: 'panel.clinikapp.app/recetas',
		lista: 'panel.clinikapp.app/lista-espera'
	};

	function onScroll() {
		scrolled = window.scrollY > 20;
	}

	const revealNodes = new Set<Element>();

	function reveal(node: Element) {
		revealNodes.add(node);
		const observer = new IntersectionObserver(
			([entry]) => {
				if (entry.isIntersecting) {
					node.classList.add('visible');
					observer.unobserve(node);
				}
			},
			{ threshold: 0.1 }
		);
		observer.observe(node);
		return {
			destroy() {
				observer.disconnect();
				revealNodes.delete(node);
			}
		};
	}

	function counter(node: HTMLElement) {
		countEl = node;
		const observer = new IntersectionObserver(
			([entry]) => {
				if (entry.isIntersecting && !counterDone) {
					counterDone = true;
					const target = 14;
					const dur = 1200;
					const start = performance.now();
					function tick(now: number) {
						const elapsed = now - start;
						const progress = Math.min(elapsed / dur, 1);
						count = Math.floor(progress * target);
						if (progress < 1) requestAnimationFrame(tick);
					}
					requestAnimationFrame(tick);
					observer.unobserve(node);
				}
			},
			{ threshold: 0.5 }
		);
		observer.observe(node);
		return {
			destroy() {
				observer.disconnect();
			}
		};
	}

	$effect(() => {
		window.addEventListener('scroll', onScroll);
		return () => window.removeEventListener('scroll', onScroll);
	});
</script>

<svelte:head>
	<style>
		@keyframes fade-up {
			from {
				opacity: 0;
				transform: translateY(30px);
			}
			to {
				opacity: 1;
				transform: translateY(0);
			}
		}
		@keyframes fade-in {
			from {
				opacity: 0;
			}
			to {
				opacity: 1;
			}
		}
		@keyframes float {
			0%,
			100% {
				transform: translateY(0) scale(1);
			}
			50% {
				transform: translateY(-20px) scale(1.05);
			}
		}
		@keyframes pulse-glow {
			0%,
			100% {
				opacity: 0.08;
				transform: scale(1);
			}
			50% {
				opacity: 0.15;
				transform: scale(1.1);
			}
		}
		@keyframes slide-up {
			from {
				opacity: 0;
				transform: translateY(60px);
			}
			to {
				opacity: 1;
				transform: translateY(0);
			}
		}
		@keyframes pop-in {
			0% {
				opacity: 0;
				transform: scale(0.5);
			}
			70% {
				transform: scale(1.1);
			}
			100% {
				opacity: 1;
				transform: scale(1);
			}
		}
		@keyframes shimmer {
			0% {
				background-position: -200% 0;
			}
			100% {
				background-position: 200% 0;
			}
		}
		@keyframes count-pulse {
			0%,
			100% {
				transform: scale(1);
			}
			50% {
				transform: scale(1.08);
			}
		}
	</style>
</svelte:head>

<!-- NAV -->
<nav class="nav" class:scrolled>
	<div class="nav-inner">
		<a href="/" class="logo reveal-target" use:reveal>
			<svg width="28" height="28" viewBox="0 0 28 28" fill="none">
				<rect width="28" height="28" rx="6" fill="#0d9488" />
				<path d="M14 7v14M7 14h14" stroke="#fff" stroke-width="2.5" stroke-linecap="round" />
			</svg>
			<span>ClinikApp</span>
		</a>
		<div class="nav-links" class:open={menuOpen}>
			<a href="#features" onclick={() => (menuOpen = false)}>Características</a>
			<a href="#how" onclick={() => (menuOpen = false)}>Cómo funciona</a>
			<a href="#pricing" onclick={() => (menuOpen = false)}>Precios</a>
			<a
				href="https://panel.clinikapp.app/login"
				target="_blank"
				rel="noopener noreferrer"
				onclick={() => (menuOpen = false)}>Iniciar sesión</a
			>
			<a href="https://panel.clinikapp.app" target="_blank" rel="noopener noreferrer" class="nav-cta"
				>Comenzar gratis</a
			>
		</div>
		<button
			class="hamburger reveal-target"
			onclick={() => (menuOpen = !menuOpen)}
			aria-label="Menú"
			use:reveal
		>
			<span></span><span></span><span></span>
		</button>
	</div>
</nav>

<!-- HERO -->
<section class="hero">
	<div class="hero-bg">
		<div class="hero-dot" style="top:10%;left:5%;animation-delay:0s"></div>
		<div class="hero-dot" style="top:60%;left:80%;animation-delay:2s"></div>
		<div class="hero-dot" style="top:30%;left:90%;animation-delay:4s"></div>
	</div>
	<div class="hero-inner">
		<div class="hero-badge reveal-target" use:reveal style="--delay:0.1s">
			🇸🇻 Hecho para consultorios en El Salvador
		</div>
		<h1 class="reveal-target" use:reveal style="--delay:0.25s">
			Tu consultorio médico<br />en un solo lugar
		</h1>
		<p class="hero-sub reveal-target" use:reveal style="--delay:0.4s">
			Centraliza expedientes, recetas, citas, consultas y analíticas en una plataforma diseñada para
			doctores salvadoreños. Olvídate del papeleo y enfócate en tus pacientes.
		</p>
		<div class="hero-actions reveal-target" use:reveal style="--delay:0.55s">
			<a
				href="https://panel.clinikapp.app"
				target="_blank"
				rel="noopener noreferrer"
				class="btn btn-primary">Comenzar prueba gratis</a
			>
			<a href="#features" class="btn btn-outline">Ver características</a>
		</div>
		<div class="hero-stats reveal-target" use:reveal style="--delay:0.7s">
			<div class="stat">
				<span class="stat-num" use:counter>{count}<span class="stat-plus">+</span></span>
				<span class="stat-label">Días de prueba gratis</span>
			</div>
			<div class="stat">
				<span class="stat-num">1<span class="stat-plus"></span></span>
				<span class="stat-label">Plataforma única</span>
			</div>
			<div class="stat">
				<span class="stat-num">100%<span class="stat-plus"></span></span>
				<span class="stat-label">En línea, sin instalación</span>
			</div>
		</div>
	</div>
</section>

<!-- FEATURES -->
<section class="section" id="features">
	<div class="section-inner">
		<h2 class="section-title reveal-target" use:reveal>
			Todo lo que necesitas para gestionar tu consultorio
		</h2>
		<p class="section-sub reveal-target" use:reveal style="--delay:0.15s">
			Una plataforma completa que reemplaza el papeleo, los cuadernos y múltiples aplicaciones.
		</p>
		<div class="features-grid">
			<div class="feature-card reveal-target" use:reveal style="--delay:0s">
				<div class="feature-icon" style="background:#ecfdf5">
					<svg
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#059669"
						stroke-width="2"
						stroke-linecap="round"
						><path d="M9 12h6" /><path d="M12 9v6" /><path
							d="M3 12a9 9 0 1 0 18 0 9 9 0 1 0-18 0"
						/></svg
					>
				</div>
				<h3>Expedientes por especialidad</h3>
				<p>
					Historial clínico ágil con antecedentes, alergias, notas SOAP, signos vitales con IMC
					automático, archivos adjuntos y resumen clínico imprimible en PDF.
				</p>
			</div>
			<div class="feature-card reveal-target" use:reveal style="--delay:0.1s">
				<div class="feature-icon" style="background:#fefce8">
					<svg
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#ca8a04"
						stroke-width="2"
						stroke-linecap="round"
						><path d="M14 3v4a1 1 0 0 0 1 1h4" /><path
							d="M17 21H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h7l5 5v11a2 2 0 0 1-2 2z"
						/><path d="M9 12h6" /><path d="M12 9v6" /></svg
					>
				</div>
				<h3>Recetas personalizables</h3>
				<p>
					6 plantillas y editor modular con tu logo, firma y sello. Imprime en Carta, Media Carta,
					A4 o A5 (1 o 2 por hoja) o envíalas por WhatsApp en segundos.
				</p>
			</div>
			<div class="feature-card reveal-target" use:reveal style="--delay:0.2s">
				<div class="feature-icon" style="background:#eff6ff">
					<svg
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#2563eb"
						stroke-width="2"
						stroke-linecap="round"
						><rect x="3" y="4" width="18" height="18" rx="2" /><line
							x1="16"
							y1="2"
							x2="16"
							y2="6"
						/><line x1="8" y1="2" x2="8" y2="6" /><line x1="3" y1="10" x2="21" y2="10" /></svg
					>
				</div>
				<h3>Citas y agenda pública</h3>
				<p>
					Calendario mensual, semanal y diario con colores por estado y reprogramación rápida.
					Comparte tu enlace privado <code>portal.clinikapp.app/k7m9p2x4q1</code> (potenciado por
					<strong>encuentraDoc</strong>) para que tus pacientes agenden en línea sin competencia.
				</p>
			</div>
			<div class="feature-card reveal-target" use:reveal style="--delay:0s">
				<div class="feature-icon" style="background:#fdf2f8">
					<svg
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#db2777"
						stroke-width="2"
						stroke-linecap="round"
						><path d="M12 2v4" /><path d="M12 18v4" /><path d="M4.93 4.93l2.83 2.83" /><path
							d="M16.24 16.24l2.83 2.83"
						/><path d="M2 12h4" /><path d="M18 12h4" /><path d="M4.93 19.07l2.83-2.83" /><path
							d="M16.24 7.76l2.83-2.83"
						/></svg
					>
				</div>
				<h3>Lista de espera y triaje</h3>
				<p>
					Cola de pacientes en tiempo real con drag-and-drop, etiquetas de urgencia y captura de
					signos vitales previos que se vinculan directo a la consulta.
				</p>
			</div>
			<div class="feature-card reveal-target" use:reveal style="--delay:0.1s">
				<div class="feature-icon" style="background:#f0f9ff">
					<svg
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#0891b2"
						stroke-width="2"
						stroke-linecap="round"><path d="M3 3v18h18" /><path d="M7 16l4-8 4 4 4-6" /></svg
					>
				</div>
				<h3>Analíticas y reportes</h3>
				<p>
					Visualiza el desempeño de tu consultorio con gráficas de consultas, ingresos, recetas y
					citas. Exporta reportes detallados por período.
				</p>
			</div>
			<div class="feature-card reveal-target" use:reveal style="--delay:0.2s">
				<div class="feature-icon" style="background:#f5f3ff">
					<svg
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#7c3aed"
						stroke-width="2"
						stroke-linecap="round"
						><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2" /><circle
							cx="9"
							cy="7"
							r="4"
						/><path d="M23 21v-2a4 4 0 0 0-3-3.87" /><path d="M16 3.13a4 4 0 0 1 0 7.75" /></svg
					>
				</div>
				<h3>Equipo y multi-sede</h3>
				<p>
					Invita a tu asistente con permisos por módulo. Con Doctor Pro gestiona hasta 3 sedes
					independientes con un solo inicio de sesión.
				</p>
			</div>
		</div>
	</div>
</section>

<!-- SHOWCASE (INTERACTIVE PREVIEW) -->
<section class="section section-alt" id="showcase">
	<div class="section-inner">
		<h2 class="section-title reveal-target" use:reveal>Explora la interfaz de ClinikApp</h2>
		<p class="section-sub reveal-target" use:reveal style="--delay:0.15s">
			Observa cómo se ve y funciona la plataforma desde tu navegador con nuestras vistas interactivas.
		</p>

		<!-- Tab Buttons -->
		<div class="showcase-tabs reveal-target" use:reveal style="--delay:0.25s">
			<button
				class="showcase-tab-btn"
				class:active={activeTab === 'expediente'}
				onclick={() => (activeTab = 'expediente')}
			>
				<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
					<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
					<polyline points="14 2 14 8 20 8"></polyline>
					<line x1="16" y1="13" x2="8" y2="13"></line>
					<line x1="16" y1="17" x2="8" y2="17"></line>
					<polyline points="10 9 9 9 8 9"></polyline>
				</svg>
				Expediente Clínico
			</button>
			<button
				class="showcase-tab-btn"
				class:active={activeTab === 'agenda'}
				onclick={() => (activeTab = 'agenda')}
			>
				<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
					<rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
					<line x1="16" y1="2" x2="16" y2="6"></line>
					<line x1="8" y1="2" x2="8" y2="6"></line>
					<line x1="3" y1="10" x2="21" y2="10"></line>
				</svg>
				Agenda Médica
			</button>
			<button
				class="showcase-tab-btn"
				class:active={activeTab === 'recetas'}
				onclick={() => (activeTab = 'recetas')}
			>
				<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
					<path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"></path>
					<path d="M14.5 9.5L9.5 14.5"></path>
					<path d="M9.5 9.5l5 5"></path>
				</svg>
				Receta Digital
			</button>
			<button
				class="showcase-tab-btn"
				class:active={activeTab === 'lista'}
				onclick={() => (activeTab = 'lista')}
			>
				<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
					<line x1="8" y1="6" x2="21" y2="6"></line>
					<line x1="8" y1="12" x2="21" y2="12"></line>
					<line x1="8" y1="18" x2="21" y2="18"></line>
					<line x1="3" y1="6" x2="3.01" y2="6"></line>
					<line x1="3" y1="12" x2="3.01" y2="12"></line>
					<line x1="3" y1="18" x2="3.01" y2="18"></line>
				</svg>
				Lista de Espera
			</button>
		</div>

		<!-- Mockup Browser Container -->
		<div class="mockup-window reveal-target" use:reveal style="--delay:0.35s">
			<div class="mockup-header">
				<div class="mockup-dots">
					<span class="dot red"></span>
					<span class="dot yellow"></span>
					<span class="dot green"></span>
				</div>
				<div class="mockup-address">{mockUrls[activeTab] ?? 'panel.clinikapp.app'}</div>
			</div>
			
			<div class="mockup-content">
				{#if activeTab === 'expediente'}
					<!-- EXPEDIENTE / SALA DE CONSULTA MOCKUP (espejo de ConsultaSala + ExpedienteResumen) -->
					<div class="mock-expediente">
						<div class="mock-sidebar">
							<div class="patient-avatar-box">
								<div class="patient-avatar">AM</div>
								<div class="patient-info">
									<span class="p-name">Alejandro Mendoza</span>
									<span class="p-meta">Edad: 34 años · Sexo: M</span>
								</div>
							</div>
							<div class="mock-patient-chips">
								<span class="p-chip"><strong>Peso:</strong> 78.4 kg</span>
								<span class="p-chip"><strong>Altura:</strong> 1.75 m</span>
							</div>
							<div class="mock-alergias-box">
								<strong>Alergias:</strong> Penicilina
							</div>
							<div class="mock-antecedentes-box">
								<div class="mock-section-head">
									<span>Antecedentes</span>
									<span class="blood-badge">O+</span>
								</div>
								<div class="mock-chip-row">
									<span class="ant-chip">Hipertensión</span>
								</div>
								<p class="ant-med"><strong>Medicación:</strong> Losartán 50 mg c/24h</p>
							</div>
							<div class="mock-vital-signs">
								<h4>Últimos signos vitales</h4>
								<div class="vital-grid">
									<div class="vital-card">
										<span class="vital-title">PA</span>
										<span class="vital-val">120/80</span>
										<span class="vital-unit">mmHg</span>
									</div>
									<div class="vital-card">
										<span class="vital-title">FC</span>
										<span class="vital-val">72</span>
										<span class="vital-unit">lpm</span>
									</div>
									<div class="vital-card">
										<span class="vital-title">Temp.</span>
										<span class="vital-val">36.5</span>
										<span class="vital-unit">°C</span>
									</div>
									<div class="vital-card vital-card--imc">
										<span class="vital-title">IMC</span>
										<span class="vital-val">25.6</span>
										<span class="vital-unit">Sobrepeso</span>
									</div>
								</div>
							</div>
							<div class="mock-hist-mini">
								<h4>Últimas consultas</h4>
								<div class="mini-row"><span>18/06/2026</span><span class="mini-rel">hace 2 semanas</span></div>
								<p class="mini-desc">Control de presión arterial</p>
								<span class="mini-link">Ver historial completo →</span>
							</div>
						</div>
						<div class="mock-main">
							<div class="mock-main-header">
								<div class="mock-sala-tabs" role="tablist">
									<button type="button" class="sala-tab" class:active={activeConsultaTab === 'consulta'} onclick={() => (activeConsultaTab = 'consulta')}>Consulta</button>
									<button type="button" class="sala-tab" class:active={activeConsultaTab === 'soap'} onclick={() => (activeConsultaTab = 'soap')}>SOAP</button>
									<button type="button" class="sala-tab" class:active={activeConsultaTab === 'vitales'} onclick={() => (activeConsultaTab = 'vitales')}>Signos vitales</button>
									<button type="button" class="sala-tab" class:active={activeConsultaTab === 'archivos'} onclick={() => (activeConsultaTab = 'archivos')}>Archivos</button>
								</div>
								<span class="badge badge-success">En curso · 08:14</span>
							</div>

							{#if activeConsultaTab === 'consulta'}
								<div class="mock-soap-fields">
									<div class="soap-field">
										<span class="soap-label">Motivo de consulta</span>
										<div class="soap-editor soap-editor--compact">Control de presión arterial y dolor lumbar leve de 3 días.</div>
									</div>
									<div class="soap-field">
										<span class="soap-label">Notas / Exploración</span>
										<div class="soap-editor soap-editor--tall">Paciente consciente, orientado, hidratado. Cardiopulmonar normal sin soplos. Dolor leve paravertebral lumbar sin irradiación.</div>
									</div>
									<div class="soap-field">
										<span class="soap-label">Diagnóstico</span>
										<div class="soap-editor soap-editor--compact">Hipertensión arterial controlada · Lumbalgia mecánica</div>
									</div>
									<div class="soap-field">
										<div class="soap-label-row">
											<span class="soap-label">Próxima cita</span>
											<span class="cal-check">☑ Usar calendario</span>
										</div>
										<div class="next-appt-input">
											<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#94a3b8" stroke-width="2" stroke-linecap="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
											<span>02/08/2026</span>
										</div>
									</div>
								</div>
							{:else if activeConsultaTab === 'soap'}
								<div class="mock-soap-grid">
									<div class="soap-field">
										<span class="soap-label">Subjetivo (S)</span>
										<div class="soap-editor soap-editor--compact">Refiere buena adherencia a Losartán; lumbalgia tras cargar peso.</div>
									</div>
									<div class="soap-field">
										<span class="soap-label">Objetivo (O)</span>
										<div class="soap-editor soap-editor--compact">PA 120/80 mmHg, FC 72 lpm, IMC 25.6. Lasègue negativo bilateral.</div>
									</div>
									<div class="soap-field">
										<span class="soap-label">Evaluación / Diagnóstico (A)</span>
										<div class="soap-editor soap-editor--compact">Hipertensión arterial controlada · Lumbalgia mecánica</div>
									</div>
									<div class="soap-field">
										<span class="soap-label">Plan (P)</span>
										<div class="soap-editor soap-editor--compact">Continuar Losartán 50 mg/día, analgesia PRN y control en 1 mes.</div>
									</div>
								</div>
							{:else if activeConsultaTab === 'vitales'}
								<div class="mock-vitales-form">
									<div class="vital-input-card"><span>Presión arterial (mmHg)</span><strong>120/80</strong></div>
									<div class="vital-input-card"><span>Frecuencia cardíaca (lpm)</span><strong>72</strong></div>
									<div class="vital-input-card"><span>Temperatura (°C)</span><strong>36.5</strong></div>
									<div class="vital-input-card"><span>Saturación O₂ (%)</span><strong>98</strong></div>
									<div class="vital-input-card"><span>Peso (kg)</span><strong>78.4</strong></div>
									<div class="vital-input-card"><span>Talla / Altura (cm)</span><strong>175</strong></div>
									<div class="imc-live-pill">IMC <strong>25.6</strong> · Sobrepeso</div>
								</div>
							{:else}
								<div class="mock-archivos-list">
									<div class="archivo-card">
										<span class="archivo-badge pdf">PDF</span>
										<div><strong>Perfil_lipidico_jun2026.pdf</strong><small>245 KB · Esta consulta</small></div>
									</div>
									<div class="archivo-card">
										<span class="archivo-badge img">IMG</span>
										<div><strong>Electrocardiograma_control.webp</strong><small>180 KB · 18/06/2026</small></div>
									</div>
								</div>
							{/if}

							<div class="mock-actions">
								<button type="button" class="btn btn-outline btn-sm">Generar receta</button>
								<button type="button" class="btn btn-primary btn-sm btn-strong">Finalizar consulta</button>
							</div>
						</div>
					</div>
				{:else if activeTab === 'agenda'}
					<!-- AGENDA MOCKUP (espejo de Citas.jsx) -->
					<div class="mock-agenda">
						<div class="agenda-header">
							<div class="agenda-nav-buttons">
								<button type="button" class="agenda-btn">&lt;</button>
								<button type="button" class="agenda-btn agenda-btn-today">Hoy</button>
								<h4>Julio 2026</h4>
								<button type="button" class="agenda-btn">&gt;</button>
							</div>
							<div class="agenda-legend-row">
								<span class="leg-dot"><i style="background:#0284c7"></i>Programada</span>
								<span class="leg-dot"><i style="background:#0d9488"></i>Confirmada</span>
								<span class="leg-dot"><i style="background:#16a34a"></i>Completada</span>
							</div>
							<div class="agenda-views">
								<button type="button" class="agenda-view-btn">Mes</button>
								<button type="button" class="agenda-view-btn active">Semana</button>
								<button type="button" class="agenda-view-btn">Día</button>
							</div>
						</div>
						<div class="agenda-booking-bar">
							<span>🔗 Enlace privado de citas (potenciado por encuentraDoc):</span>
							<code>portal.clinikapp.app/k7m9p2x4q1</code>
						</div>
						<div class="calendar-grid">
							<div class="calendar-grid-inner">
								<div class="calendar-header-cells">
									<div class="time-col-header"></div>
									<div class="day-col-header">Lun 01</div>
									<div class="day-col-header active">Mar 02 (Hoy)</div>
									<div class="day-col-header">Mié 03</div>
									<div class="day-col-header">Jue 04</div>
									<div class="day-col-header">Vie 05</div>
								</div>
								<div class="calendar-body">
									<div class="calendar-row">
										<div class="time-cell">08:00 AM</div>
										<div class="calendar-cell"></div>
										<div class="calendar-cell">
											<div class="appointment app-completed" style="top:5px;height:50px">
												<span class="app-time">08:00 - 08:45 AM</span>
												<span class="app-pat">Roberto Gómez</span>
											</div>
										</div>
										<div class="calendar-cell"></div>
										<div class="calendar-cell">
											<div class="appointment app-completed" style="top:5px;height:50px">
												<span class="app-time">08:00 - 08:30 AM</span>
												<span class="app-pat">María Torres</span>
											</div>
										</div>
										<div class="calendar-cell"></div>
									</div>
									<div class="calendar-row">
										<div class="time-cell">09:00 AM</div>
										<div class="calendar-cell">
											<div class="appointment app-confirmed" style="top:10px;height:70px">
												<span class="app-time">09:15 - 10:00 AM</span>
												<span class="app-pat">Elena Rivas</span>
											</div>
										</div>
										<div class="calendar-cell">
											<div class="appointment app-active" style="top:0px;height:60px">
												<span class="app-time">09:00 - 09:45 AM</span>
												<span class="app-pat">Alejandro Mendoza</span>
												<span class="app-status-badge">Confirmada</span>
											</div>
										</div>
										<div class="calendar-cell"></div>
										<div class="calendar-cell"></div>
										<div class="calendar-cell">
											<div class="appointment app-confirmed" style="top:5px;height:55px">
												<span class="app-time">09:00 - 09:45 AM</span>
												<span class="app-pat">Luis Guardado</span>
											</div>
										</div>
									</div>
									<div class="calendar-row">
										<div class="time-cell">10:00 AM</div>
										<div class="calendar-cell"></div>
										<div class="calendar-cell">
											<div class="appointment app-pending" style="top:15px;height:50px">
												<span class="app-time">10:15 - 11:00 AM</span>
												<span class="app-pat">Patricia Araujo</span>
											</div>
										</div>
										<div class="calendar-cell">
											<div class="appointment app-confirmed" style="top:5px;height:55px">
												<span class="app-time">10:00 - 10:45 AM</span>
												<span class="app-pat">Carlos Martínez</span>
											</div>
										</div>
										<div class="calendar-cell"></div>
										<div class="calendar-cell"></div>
									</div>
								</div>
							</div>
						</div>
					</div>
				{:else if activeTab === 'recetas'}
					<!-- RECETAS MOCKUP (espejo de RecetaDocument v3) -->
					<div class="mock-recetas">
						<div class="rx-template-bar">
							<span class="rx-tpl-label">Plantilla:</span>
							<button type="button" class="rx-tpl-pill" class:active={activeRxTemplate === 'moderna'} onclick={() => (activeRxTemplate = 'moderna')}>Moderna</button>
							<button type="button" class="rx-tpl-pill" class:active={activeRxTemplate === 'clasica'} onclick={() => (activeRxTemplate = 'clasica')}>Clásica</button>
							<button type="button" class="rx-tpl-pill" class:active={activeRxTemplate === 'minimalista'} onclick={() => (activeRxTemplate = 'minimalista')}>Minimalista</button>
							<span class="rx-tpl-more">+3 más (Clínica · Ejecutiva · Preimpresa)</span>
						</div>
						<div class="receta-preview-container">
							<div class="receta-paper rx-tpl-{activeRxTemplate}">
								<div class="receta-header rx-hd-{activeRxTemplate}">
									<div class="clinic-logo-area">
										<div class="rx-logo-tile">
											<svg width="22" height="22" viewBox="0 0 28 28" fill="none">
												<rect width="28" height="28" rx="6" fill="#0d9488" />
												<path d="M14 7v14M7 14h14" stroke="#fff" stroke-width="2.5" stroke-linecap="round" />
											</svg>
										</div>
										<div>
											<h4>Clínica Central</h4>
											<span>Dra. Sofía Meléndez · Medicina General · JVPM 14592</span>
										</div>
									</div>
									<div class="clinic-contact-area">
										<span>Col. Escalón, San Salvador</span>
										<span>Tel: 2244-5566</span>
									</div>
								</div>
								<div class="receta-meta rx-meta-{activeRxTemplate}">
									<div class="meta-row">
										<span><strong>Paciente:</strong> Alejandro Mendoza</span>
										<span><strong>Fecha:</strong> 02/07/2026</span>
									</div>
									<div class="meta-row">
										<span><strong>Edad:</strong> 34 años · <strong>Peso:</strong> 78.4 kg</span>
										<span><strong>Diagnóstico:</strong> HTA controlada</span>
									</div>
								</div>
								<div class="receta-body">
									<div class="rx-symbol">Rx</div>
									<ol class="medications-list rx-meds-{activeRxTemplate}">
										<li>
											<strong>Losartán 50 mg</strong>
											<p>1 tableta VO cada 24 horas · 30 días</p>
										</li>
										<li>
											<strong>Paracetamol 500 mg</strong>
											<p>1 tableta VO cada 6 horas PRN dolor · 5 días</p>
										</li>
									</ol>
								</div>
								<div class="receta-footer rx-footer-dual">
									<div class="signature-line">
										<span class="sig-script">Sofía Meléndez</span>
										<span class="sig-label">Firma médica</span>
									</div>
									<div class="signature-line">
										<div class="stamp-simulated">
											<span>DRA. SOFÍA MELÉNDEZ</span>
											<span>JVPM 14592</span>
											<span>Clínica Central</span>
										</div>
										<span class="sig-label">Sello</span>
									</div>
								</div>
							</div>
							<div class="receta-actions-pane">
								<h4>Diseño modular</h4>
								<p>Elige entre 6 plantillas, reordena bloques y ajusta el papel antes de imprimir o compartir.</p>
								<div class="rx-spec-chips">
									<span>Carta</span><span>Media Carta</span><span>A4</span><span>A5</span><span>2 por hoja</span>
								</div>
								<div class="action-buttons-group">
									<button type="button" class="btn btn-outline" style="justify-content:center">
										<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9V2h12v7"></path><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"></path><rect x="6" y="14" width="12" height="8"></rect></svg>
										Imprimir / PDF
									</button>
									<a href="https://wa.me/50377310932?text=Hola,%20me%20interesa%20ver%20una%20receta%20de%20ejemplo%20de%20ClinikApp" target="_blank" rel="noopener noreferrer" class="btn btn-primary" style="justify-content:center;background:#25d366;border-color:#25d366">
										<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
											<path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/>
										</svg>
										Enviar por WhatsApp
									</a>
								</div>
							</div>
						</div>
					</div>
				{:else if activeTab === 'lista'}
					<!-- LISTA DE ESPERA MOCKUP (espejo de ListaEspera.jsx) -->
					<div class="mock-lista">
						<div class="lista-header">
							<h3>Lista de Espera — Hoy</h3>
							<button type="button" class="btn btn-primary btn-sm">+ Agregar a la lista</button>
						</div>
						<div class="lista-stats">
							<div class="l-stat">
								<span class="l-stat-val">1</span>
								<span class="l-stat-lbl">En consulta</span>
							</div>
							<div class="l-stat">
								<span class="l-stat-val">2</span>
								<span class="l-stat-lbl">En espera</span>
							</div>
							<div class="l-stat">
								<span class="l-stat-val">4</span>
								<span class="l-stat-lbl">Atendidos</span>
							</div>
						</div>

						<div class="lista-group">
							<div class="lista-group-title"><span class="group-dot dot-live"></span> En consulta</div>
							<div class="queue-card queue-card--live">
								<div class="queue-main">
									<div>
										<strong>Alejandro Mendoza</strong>
										<span class="q-sub">34 años · Control de presión · Consulta general · $25.00</span>
										<div class="q-tags">
											<span class="q-vitals">PA 120/80 · 36.5 °C</span>
											<span class="badge badge-info">Pagado · Efectivo</span>
										</div>
									</div>
								</div>
								<div class="queue-actions">
									<button type="button" class="table-action-btn vital-btn">Signos vitales</button>
									<button type="button" class="table-action-btn complete-btn">Terminar</button>
								</div>
							</div>
						</div>

						<div class="lista-group">
							<div class="lista-group-title"><span class="group-dot dot-wait"></span> En espera</div>
							<div class="queue-card">
								<div class="queue-main">
									<span class="drag-grip" aria-hidden="true">⋮⋮</span>
									<div>
										<strong>Mariana Rodríguez</strong>
										<span class="q-sub">28 años · Fiebre de 2 días · Primera vez · $30.00</span>
										<div class="q-tags">
											<span class="badge badge-danger">Urgente</span>
											<span class="q-vitals">38.2 °C · FC 96</span>
										</div>
									</div>
								</div>
								<div class="queue-actions">
									<button type="button" class="table-action-btn vital-btn">Signos vitales</button>
									<button type="button" class="table-action-btn call-btn">Llamar</button>
								</div>
							</div>
							<div class="queue-card">
								<div class="queue-main">
									<span class="drag-grip" aria-hidden="true">⋮⋮</span>
									<div>
										<strong>Juan Carlos Pérez</strong>
										<span class="q-sub">41 años · Chequeo general · Consulta control · $20.00</span>
										<div class="q-tags">
											<span class="badge badge-waiting">Control</span>
										</div>
									</div>
								</div>
								<div class="queue-actions">
									<button type="button" class="table-action-btn vital-btn">Signos vitales</button>
									<button type="button" class="table-action-btn call-btn">Llamar</button>
								</div>
							</div>
						</div>
					</div>
				{/if}
			</div>
		</div>
	</div>
</section>

<!-- HOW IT WORKS -->
<section class="section section-alt" id="how">
	<div class="section-inner">
		<h2 class="section-title reveal-target" use:reveal>Cómo empezar en 3 pasos</h2>
		<p class="section-sub reveal-target" use:reveal style="--delay:0.15s">
			En minutos puedes tener tu consultorio configurado y listo para usar.
		</p>
		<div class="steps">
			<div class="step reveal-target" use:reveal style="--delay:0s">
				<div class="step-num">1</div>
				<h3>Crea tu cuenta</h3>
				<p>Regístrate con tu correo electrónico. Sin tarjeta de crédito, sin compromisos.</p>
			</div>
			<div class="step-arrow reveal-target" use:reveal style="--delay:0.2s">
				<svg width="40" height="40" viewBox="0 0 40 40" fill="none"
					><path
						d="M15 10l10 10-10 10"
						stroke="#0d9488"
						stroke-width="3"
						stroke-linecap="round"
						stroke-linejoin="round"
					/></svg
				>
			</div>
			<div class="step reveal-target" use:reveal style="--delay:0.3s">
				<div class="step-num">2</div>
				<h3>Configura tu consultorio</h3>
				<p>
					Personaliza horarios, servicios, tipos de consulta, diseño de recetas y más en solo 4
					pasos.
				</p>
			</div>
			<div class="step-arrow reveal-target" use:reveal style="--delay:0.45s">
				<svg width="40" height="40" viewBox="0 0 40 40" fill="none"
					><path
						d="M15 10l10 10-10 10"
						stroke="#0d9488"
						stroke-width="3"
						stroke-linecap="round"
						stroke-linejoin="round"
					/></svg
				>
			</div>
			<div class="step reveal-target" use:reveal style="--delay:0.5s">
				<div class="step-num">3</div>
				<h3>Empieza a atender</h3>
				<p>
					Registra pacientes, agenda citas, genera recetas y gestiona tu consultorio desde cualquier
					dispositivo.
				</p>
			</div>
		</div>
	</div>
</section>

<!-- PRICING -->
<section class="section" id="pricing">
	<div class="section-inner">
		<h2 class="section-title reveal-target" use:reveal>Precios simples, sin sorpresas</h2>
		<p class="section-sub reveal-target" use:reveal style="--delay:0.15s">
			Prueba gratis por 14 días sin tarjeta de crédito. Paga mensual o anual (2 meses gratis).
		</p>

		<div class="billing-toggle reveal-target" use:reveal style="--delay:0.2s" role="group" aria-label="Periodicidad de pago">
			<button
				type="button"
				class="billing-toggle-btn"
				class:active={billingPeriod === 'mensual'}
				onclick={() => (billingPeriod = 'mensual')}
			>
				Mensual
			</button>
			<button
				type="button"
				class="billing-toggle-btn"
				class:active={billingPeriod === 'anual'}
				onclick={() => (billingPeriod = 'anual')}
			>
				Anual <span class="billing-save-pill">2 meses gratis</span>
			</button>
		</div>

		<div class="pricing-grid">
			<div class="pricing-card reveal-target" use:reveal style="--delay:0s">
				<div class="pricing-name">Prueba gratis</div>
				<div class="pricing-price">$0<span>/14 días</span></div>
				<p class="pricing-desc">Todo lo que necesitas para probar la plataforma en tu consultorio.</p>
				<ul class="pricing-features">
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						14 días de acceso completo
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Todas las funciones clínicas
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Configuración guiada en minutos
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Sin tarjeta de crédito
					</li>
				</ul>
				<a
					href="https://panel.clinikapp.app"
					target="_blank"
					rel="noopener noreferrer"
					class="btn btn-outline"
					style="width:100%;justify-content:center">Comenzar prueba</a
				>
			</div>

			<div class="pricing-card featured reveal-target" use:reveal style="--delay:0.2s">
				<div class="pricing-popular">Más popular</div>
				<div class="pricing-name">Individual</div>
				<div class="pricing-price">
					{billingPeriod === 'anual' ? '$99.90' : '$9.99'}<span>{billingPeriod === 'anual' ? '/año' : '/mes'}</span>
				</div>
				{#if billingPeriod === 'anual'}
					<p class="pricing-saving">Equivale a $8.33/mes · Ahorras $19.98 al año</p>
				{/if}
				<p class="pricing-desc">Un consultorio completo para tu práctica médica diaria.</p>
				<ul class="pricing-features">
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						1 consultorio y 1 asistente incluidos
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Pacientes, consultas SOAP y recetas ilimitadas
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Expediente por especialidad, signos vitales e IMC
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						6 plantillas de receta + WhatsApp y PDF
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Citas, lista de espera con triaje y reportes
					</li>
				</ul>
				<a
					href="https://panel.clinikapp.app"
					target="_blank"
					rel="noopener noreferrer"
					class="btn btn-primary"
					style="width:100%;justify-content:center">Elegir Individual</a
				>
			</div>

			<div class="pricing-card reveal-target" use:reveal style="--delay:0.4s">
				<div class="pricing-name">Doctor Pro</div>
				<div class="pricing-price">
					{billingPeriod === 'anual' ? '$149.90' : '$14.99'}<span>{billingPeriod === 'anual' ? '/año' : '/mes'}</span>
				</div>
				{#if billingPeriod === 'anual'}
					<p class="pricing-saving">Equivale a $12.49/mes · Ahorras $29.98 al año</p>
				{/if}
				<p class="pricing-desc">Atiende en hasta 3 sedes con un solo acceso.</p>
				<ul class="pricing-features">
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Hasta 3 consultorios (sedes) con un solo login
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						1 asistente independiente por sede
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Caja, citas, horarios y receta separados por sede
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Cambio rápido de sede sin cerrar sesión
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						Todas las funciones del plan Individual
					</li>
				</ul>
				<a
					href="https://panel.clinikapp.app"
					target="_blank"
					rel="noopener noreferrer"
					class="btn btn-outline"
					style="width:100%;justify-content:center">Elegir Doctor Pro</a
				>
			</div>
		</div>

		<div class="addon-card reveal-target" use:reveal style="--delay:0.42s">
			<div class="addon-main">
				<span class="addon-badge">Add-on oficial · Sincronizado en tiempo real</span>
				<div class="addon-header-row">
					<div>
						<h3 class="addon-title">encuentraDoc — Tu agenda privada para redes y anuncios</h3>
						<p class="addon-subtitle">
							Convierte tráfico de Instagram, TikTok, WhatsApp y Meta Ads en citas confirmadas dentro de tu agenda clínica.
						</p>
					</div>
					<div class="addon-price-box">
						<div class="addon-price">+$5.00<span>/mes</span></div>
						<div class="addon-trial">15 días gratis al activarlo desde tu panel</div>
						<div class="addon-sedes-note">1 add-on cubre hasta tus 3 sedes en Doctor Pro</div>
					</div>
				</div>
				<ul class="addon-bullets">
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#0d9488" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						<span>Enlace privado sin competencia (<code>portal.clinikapp.app/k7m9p2x4q1</code>) para Instagram, WhatsApp y Ads</span>
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#0d9488" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						<span>Atribución UTM por campaña para saber qué red social o anuncio llena tu consulta</span>
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#0d9488" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						<span>Correos automáticos de confirmación con archivo <code>.ics</code> para el calendario del paciente</span>
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#0d9488" stroke-width="2.5" stroke-linecap="round"><polyline points="20 6 9 17 4 12" /></svg>
						<span>Cero dobles reservas con tu agenda clínica: horarios, bloqueos y citas en vivo</span>
					</li>
				</ul>
				<div class="addon-actions">
					<a
						href="https://panel.clinikapp.app"
						target="_blank"
						rel="noopener noreferrer"
						class="btn btn-primary"
					>
						Activar con ClinikApp
					</a>
					<a
						href="https://portal.clinikapp.app"
						target="_blank"
						rel="noopener noreferrer"
						class="btn btn-outline"
					>
						Conocer encuentraDoc
					</a>
				</div>
			</div>
		</div>

		<p class="pricing-roadmap reveal-target" use:reveal style="--delay:0.45s">
			¿Tienes una clínica o red médica con varios doctores? Próximamente planes
			<strong>Clínica</strong> (desde $34.99/mes).
			<a
				href="https://wa.me/50377310932?text=Hola,%20me%20interesa%20un%20plan%20para%20Cl%C3%ADnica%20o%20Red%20M%C3%A9dica%20en%20ClinikApp"
				target="_blank"
				rel="noopener noreferrer">Escríbenos por WhatsApp →</a
			>
		</p>
	</div>
</section>

<!-- CTA FINAL -->
<section class="section cta-section" id="cta">
	<div class="section-inner">
		<div class="cta-box reveal-target" use:reveal>
			<h2>Listo para digitalizar tu consultorio</h2>
			<p>
				Únete a los doctores que ya confían en ClinikApp para gestionar su práctica médica en El
				Salvador.
			</p>
			<a
				href="https://panel.clinikapp.app"
				target="_blank"
				rel="noopener noreferrer"
				class="btn btn-primary btn-lg">Comenzar gratis — 14 días de prueba</a
			>
			<p class="cta-note">Sin tarjeta de crédito. Cancela cuando quieras.</p>
		</div>
	</div>
</section>

<!-- WHATSAPP FLOATING -->
<a
	href="https://wa.me/50377310932"
	target="_blank"
	rel="noopener noreferrer"
	class="whatsapp-float"
	aria-label="Contactar por WhatsApp"
>
	<svg width="28" height="28" viewBox="0 0 32 32" fill="none">
		<path
			d="M16 2C8.268 2 2 8.268 2 16c0 3.073.884 5.944 2.414 8.354L2 30l5.753-2.353A13.94 13.94 0 0 0 16 30c7.732 0 14-6.268 14-14S23.732 2 16 2z"
			fill="white"
		/>
		<path
			d="M16 4a12 12 0 0 1 0 24c-2.008 0-3.9-.494-5.564-1.366L6 28l1.548-4.114A11.96 11.96 0 0 1 4 16 12 12 0 0 1 16 4z"
			fill="#25D366"
		/>
		<path
			d="M22.1 17.6c-.3-.15-1.7-.85-1.95-.95-.25-.1-.45-.15-.65.15s-.75.95-.9 1.15-.35.2-.65.05c-1.05-.5-1.95-1.1-2.75-1.9-.6-.55-1-1.2-1.1-1.55-.1-.35 0-.5.15-.7.15-.15.3-.4.45-.6.15-.2.2-.35.3-.55.1-.2.05-.4-.05-.55-.1-.15-.65-1.6-.9-2.2-.25-.6-.5-.5-.65-.5s-.35-.05-.55-.05c-.2 0-.5.1-.8.35-.3.25-1.05 1.05-1.05 2.55s1.1 2.95 1.25 3.15c.15.2 2.1 3.3 5.2 4.5 3.1 1.2 3.1.8 3.65.75.55-.05 1.75-.7 2-1.4.25-.7.25-1.3.15-1.4-.1-.1-.25-.15-.5-.25z"
			fill="white"
		/>
	</svg>
</a>

<!-- FOOTER -->
<footer class="footer">
	<div class="footer-inner reveal-target" use:reveal>
		<div class="footer-brand">
			<div class="logo">
				<svg width="24" height="24" viewBox="0 0 28 28" fill="none">
					<rect width="28" height="28" rx="6" fill="#0d9488" />
					<path d="M14 7v14M7 14h14" stroke="#fff" stroke-width="2.5" stroke-linecap="round" />
				</svg>
				<span>ClinikApp</span>
			</div>
			<p>Sistema de gestión médica para consultorios en El Salvador.</p>
		</div>
		<div class="footer-links">
			<div class="footer-col">
				<h4>Producto</h4>
				<a href="#features">Características</a>
				<a href="#pricing">Precios</a>
				<a href="https://panel.clinikapp.app/login" target="_blank" rel="noopener noreferrer"
					>Iniciar sesión</a
				>
			</div>
			<div class="footer-col">
				<h4>Contacto</h4>
				<a href="mailto:info@clinikapp.com">info@clinikapp.com</a>
				<a href="https://wa.me/50377310932" target="_blank" rel="noopener noreferrer"
					>+503 7731 0932</a
				>
				<span>El Salvador</span>
			</div>
		</div>
	</div>
	<div class="footer-bottom">
		<p>&copy; 2026 ClinikApp. Todos los derechos reservados.</p>
	</div>
</footer>

<style>
	/* ===== NAV ===== */
	.nav {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 100;
		padding: 1rem 0;
		transition:
			background 0.3s,
			box-shadow 0.3s,
			padding 0.3s;
	}
	.nav.scrolled {
		background: rgba(255, 255, 255, 0.95);
		backdrop-filter: blur(12px);
		box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
		padding: 0.6rem 0;
	}
	.nav-inner {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 1.5rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
	}
	.logo {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		font-weight: 700;
		font-size: 1.25rem;
		color: #0d9488;
	}
	.nav-links {
		display: flex;
		align-items: center;
		gap: 2rem;
	}
	.nav-links a {
		font-size: 0.9rem;
		font-weight: 500;
		color: #475569;
		transition: color 0.2s;
	}
	.nav-links a:hover {
		color: #0d9488;
	}
	.nav-cta {
		background: #0d9488;
		color: white !important;
		padding: 0.5rem 1.25rem;
		border-radius: 8px;
		font-weight: 600 !important;
		transition:
			background 0.2s,
			transform 0.2s !important;
	}
	.nav-cta:hover {
		background: #0f766e !important;
		transform: translateY(-1px) !important;
	}
	.hamburger {
		display: none;
		flex-direction: column;
		gap: 5px;
		background: none;
		border: none;
		cursor: pointer;
		padding: 4px;
	}
	.hamburger span {
		width: 24px;
		height: 2px;
		background: #1e293b;
		border-radius: 2px;
		transition: 0.3s;
	}

	/* ===== ANIMATIONS BASE ===== */
	:global(.reveal-target) {
		opacity: 0;
		transform: translateY(30px);
		transition:
			opacity 0.6s ease-out,
			transform 0.6s ease-out;
		transition-delay: var(--delay, 0s);
	}
	:global(.reveal-target.visible) {
		opacity: 1;
		transform: translateY(0);
	}

	/* ===== HERO ===== */
	.hero {
		min-height: 100vh;
		display: flex;
		align-items: center;
		position: relative;
		overflow: hidden;
		background: linear-gradient(135deg, #f0fdfa 0%, #f8fafc 50%, #ecfdf5 100%);
	}
	.hero-bg {
		position: absolute;
		inset: 0;
		pointer-events: none;
	}
	.hero-dot {
		position: absolute;
		width: 300px;
		height: 300px;
		border-radius: 50%;
		background: radial-gradient(circle, rgba(13, 148, 136, 0.08) 0%, transparent 70%);
		animation: pulse-glow 6s ease-in-out infinite;
	}
	.hero-inner {
		max-width: 1200px;
		margin: 0 auto;
		padding: 6rem 1.5rem 4rem;
		position: relative;
		z-index: 1;
		text-align: center;
	}
	.hero-badge {
		display: inline-flex;
		background: rgba(13, 148, 136, 0.1);
		color: #0d9488;
		padding: 0.4rem 1rem;
		border-radius: 100px;
		font-size: 0.85rem;
		font-weight: 600;
		margin-bottom: 1.5rem;
	}
	.hero-inner h1 {
		font-size: 3.5rem;
		font-weight: 800;
		line-height: 1.15;
		letter-spacing: -0.03em;
		color: #0f172a;
		margin-bottom: 1.25rem;
	}
	.hero-sub {
		font-size: 1.15rem;
		color: #64748b;
		max-width: 600px;
		margin: 0 auto 2rem;
		line-height: 1.7;
	}
	.hero-actions {
		display: flex;
		gap: 1rem;
		justify-content: center;
		flex-wrap: wrap;
		margin-bottom: 3.5rem;
	}
	.hero-stats {
		display: flex;
		gap: 3rem;
		justify-content: center;
		flex-wrap: wrap;
	}
	.stat {
		text-align: center;
	}
	.stat-num {
		display: block;
		font-size: 2rem;
		font-weight: 800;
		color: #0d9488;
		line-height: 1.2;
	}
	.stat-plus {
		font-size: 1.4rem;
	}
	.stat-label {
		font-size: 0.85rem;
		color: #64748b;
		font-weight: 500;
	}

	/* ===== SECTIONS ===== */
	.section {
		padding: 5rem 0;
	}
	.section-alt {
		background: #f8fafc;
	}
	.section-inner {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 1.5rem;
	}
	.section-title {
		font-size: 2.25rem;
		font-weight: 800;
		text-align: center;
		color: #0f172a;
		letter-spacing: -0.02em;
		margin-bottom: 0.75rem;
	}
	.section-sub {
		text-align: center;
		color: #64748b;
		font-size: 1.05rem;
		max-width: 550px;
		margin: 0 auto 3.5rem;
		line-height: 1.7;
	}

	/* ===== BUTTONS ===== */
	.btn {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.75rem 1.75rem;
		border-radius: 10px;
		font-size: 0.95rem;
		font-weight: 600;
		transition: all 0.2s;
		cursor: pointer;
		border: none;
		position: relative;
		overflow: hidden;
	}
	.btn::after {
		content: '';
		position: absolute;
		inset: 0;
		background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.15), transparent);
		background-size: 200% 100%;
		animation: shimmer 3s ease-in-out infinite;
		pointer-events: none;
	}
	.btn-primary {
		background: #0d9488;
		color: white;
	}
	.btn-primary:hover {
		background: #0f766e;
		transform: translateY(-2px);
		box-shadow: 0 8px 24px rgba(13, 148, 136, 0.35);
	}
	.btn-outline {
		background: transparent;
		color: #0d9488;
		border: 2px solid #0d9488;
	}
	.btn-outline::after {
		display: none;
	}
	.btn-outline:hover {
		background: #0d9488;
		color: white;
		transform: translateY(-2px);
	}
	.btn-lg {
		padding: 1rem 2.5rem;
		font-size: 1.05rem;
	}

	/* ===== FEATURES ===== */
	.features-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
	}
	.feature-card {
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 16px;
		padding: 1.75rem;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease,
			border-color 0.3s ease;
	}
	.feature-card:hover {
		transform: translateY(-6px);
		box-shadow: 0 16px 32px rgba(0, 0, 0, 0.08);
		border-color: #0d9488;
	}
	.feature-card:hover .feature-icon {
		transform: scale(1.1) rotate(-3deg);
	}
	.feature-icon {
		width: 48px;
		height: 48px;
		border-radius: 12px;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 1.25rem;
		transition: transform 0.3s ease;
	}
	.feature-card h3 {
		font-size: 1.1rem;
		font-weight: 700;
		margin-bottom: 0.5rem;
		color: #0f172a;
	}
	.feature-card p {
		font-size: 0.9rem;
		color: #64748b;
		line-height: 1.65;
	}
	.feature-card code {
		background: #f0fdfa;
		color: #0f766e;
		padding: 0.1rem 0.35rem;
		border-radius: 5px;
		font-family: monospace;
		font-size: 0.8rem;
		font-weight: 600;
		word-break: break-all;
	}

	/* ===== STEPS ===== */
	.steps {
		display: flex;
		align-items: center;
		gap: 1.5rem;
		justify-content: center;
	}
	.step {
		text-align: center;
		flex: 1;
		max-width: 280px;
	}
	.step-num {
		width: 56px;
		height: 56px;
		border-radius: 50%;
		background: #0d9488;
		color: white;
		font-size: 1.5rem;
		font-weight: 700;
		display: flex;
		align-items: center;
		justify-content: center;
		margin: 0 auto 1rem;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease;
	}
	.step:hover .step-num {
		transform: scale(1.1);
		box-shadow: 0 8px 24px rgba(13, 148, 136, 0.35);
	}
	.step h3 {
		font-size: 1.1rem;
		font-weight: 700;
		margin-bottom: 0.5rem;
		color: #0f172a;
	}
	.step p {
		font-size: 0.9rem;
		color: #64748b;
		line-height: 1.6;
	}
	.step-arrow {
		flex-shrink: 0;
		color: #0d9488;
	}

	/* ===== PRICING ===== */
	.billing-toggle {
		display: inline-flex;
		align-items: center;
		gap: 0.25rem;
		background: #f1f5f9;
		padding: 0.3rem;
		border-radius: 100px;
		margin: 0 auto 2.25rem;
		position: relative;
		left: 50%;
		transform: translateX(-50%);
	}
	.billing-toggle-btn {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		border: none;
		background: transparent;
		color: #475569;
		font-size: 0.9rem;
		font-weight: 600;
		padding: 0.55rem 1.15rem;
		border-radius: 100px;
		cursor: pointer;
		transition:
			background 0.2s ease,
			color 0.2s ease,
			box-shadow 0.2s ease;
	}
	.billing-toggle-btn.active {
		background: #ffffff;
		color: #0f172a;
		box-shadow: 0 2px 6px rgba(15, 23, 42, 0.08);
	}
	.billing-save-pill {
		background: #ccfbf1;
		color: #0f766e;
		font-size: 0.72rem;
		font-weight: 700;
		padding: 0.15rem 0.55rem;
		border-radius: 100px;
	}
	.pricing-saving {
		font-size: 0.82rem;
		font-weight: 600;
		color: #0f766e;
		margin: -0.4rem 0 0.75rem;
	}
	.pricing-roadmap {
		text-align: center;
		margin-top: 2.25rem;
		font-size: 0.92rem;
		color: #475569;
	}
	.pricing-roadmap a {
		color: #0d9488;
		font-weight: 600;
		margin-left: 0.35rem;
		text-decoration: underline;
		text-underline-offset: 3px;
	}
	/* ===== ADD-ON OFICIAL CARD ===== */
	.addon-card {
		max-width: 1084px;
		margin: 2.5rem auto 0;
		background: linear-gradient(135deg, #f0fdfa 0%, #ffffff 55%);
		border: 2px solid #0d9488;
		border-radius: 16px;
		padding: 2rem;
		box-shadow: 0 12px 32px rgba(13, 148, 136, 0.1);
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease;
	}
	.addon-card:hover {
		transform: translateY(-3px);
		box-shadow: 0 18px 40px rgba(13, 148, 136, 0.16);
	}
	.addon-main {
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
	}
	.addon-badge {
		display: inline-flex;
		align-items: center;
		width: fit-content;
		background: #ccfbf1;
		color: #0f766e;
		border: 1px solid #99f6e4;
		padding: 0.3rem 0.85rem;
		border-radius: 100px;
		font-size: 0.8rem;
		font-weight: 700;
	}
	.addon-header-row {
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
		gap: 2rem;
	}
	.addon-title {
		font-size: 1.35rem;
		font-weight: 800;
		color: #0f172a;
		margin-bottom: 0.4rem;
		letter-spacing: -0.01em;
	}
	.addon-subtitle {
		font-size: 0.95rem;
		color: #475569;
		line-height: 1.6;
		max-width: 600px;
	}
	.addon-price-box {
		text-align: right;
		flex-shrink: 0;
		background: #ffffff;
		border: 1px solid #ccfbf1;
		border-radius: 12px;
		padding: 0.9rem 1.2rem;
	}
	.addon-price {
		font-size: 2rem;
		font-weight: 800;
		color: #0d9488;
		line-height: 1.1;
	}
	.addon-price span {
		font-size: 0.95rem;
		font-weight: 600;
		color: #64748b;
	}
	.addon-trial {
		font-size: 0.82rem;
		font-weight: 700;
		color: #0f766e;
		margin-top: 0.3rem;
	}
	.addon-sedes-note {
		font-size: 0.76rem;
		color: #64748b;
		margin-top: 0.15rem;
	}
	.addon-bullets {
		list-style: none;
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 0.75rem 1.5rem;
	}
	.addon-bullets li {
		display: flex;
		align-items: flex-start;
		gap: 0.55rem;
		font-size: 0.9rem;
		color: #334155;
		line-height: 1.5;
	}
	.addon-bullets li svg {
		flex-shrink: 0;
		margin-top: 2px;
	}
	.addon-bullets code {
		background: #f1f5f9;
		color: #0f766e;
		padding: 0.08rem 0.35rem;
		border-radius: 4px;
		font-family: monospace;
		font-size: 0.82rem;
		font-weight: 600;
	}
	.addon-actions {
		display: flex;
		gap: 0.9rem;
		flex-wrap: wrap;
		padding-top: 0.25rem;
	}
	.pricing-grid {
		display: flex;
		gap: 2rem;
		justify-content: center;
		align-items: start;
	}
	.pricing-card {
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 16px;
		padding: 2rem;
		width: 340px;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease,
			border-color 0.3s ease;
	}
	.pricing-card:hover {
		transform: translateY(-4px);
		box-shadow: 0 16px 32px rgba(0, 0, 0, 0.08);
	}
	.pricing-card.featured {
		border-color: #0d9488;
		border-width: 2px;
		position: relative;
	}
	.pricing-card.featured:hover {
		box-shadow: 0 16px 40px rgba(13, 148, 136, 0.15);
	}
	.pricing-popular {
		position: absolute;
		top: -12px;
		left: 50%;
		transform: translateX(-50%);
		background: #0d9488;
		color: white;
		padding: 0.25rem 1rem;
		border-radius: 100px;
		font-size: 0.8rem;
		font-weight: 600;
		animation: float 3s ease-in-out infinite;
	}
	.pricing-name {
		font-size: 1.1rem;
		font-weight: 700;
		color: #0f172a;
		margin-bottom: 0.5rem;
	}
	.pricing-price {
		font-size: 2.5rem;
		font-weight: 800;
		color: #0f172a;
		margin-bottom: 0.75rem;
	}
	.pricing-price span {
		font-size: 1rem;
		font-weight: 500;
		color: #64748b;
	}
	.pricing-desc {
		font-size: 0.9rem;
		color: #64748b;
		margin-bottom: 1.5rem;
		line-height: 1.5;
	}
	.pricing-features {
		list-style: none;
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
		margin-bottom: 2rem;
	}
	.pricing-features li {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		font-size: 0.9rem;
		color: #334155;
		transition: transform 0.2s ease;
	}
	.pricing-card:hover .pricing-features li {
		transform: translateX(3px);
	}
	.pricing-card:hover .pricing-features li:nth-child(2) {
		transition-delay: 0.05s;
	}
	.pricing-card:hover .pricing-features li:nth-child(3) {
		transition-delay: 0.1s;
	}

	/* ===== CTA ===== */
	.cta-section {
		background: linear-gradient(135deg, #0d9488 0%, #0f766e 100%);
		position: relative;
		overflow: hidden;
	}
	.cta-section::before {
		content: '';
		position: absolute;
		inset: 0;
		background:
			radial-gradient(circle at 20% 50%, rgba(255, 255, 255, 0.05) 0%, transparent 50%),
			radial-gradient(circle at 80% 50%, rgba(255, 255, 255, 0.05) 0%, transparent 50%);
		pointer-events: none;
	}
	.cta-box {
		text-align: center;
		color: white;
		padding: 3rem 0;
		position: relative;
		z-index: 1;
	}
	.cta-box h2 {
		font-size: 2.25rem;
		font-weight: 800;
		margin-bottom: 1rem;
		letter-spacing: -0.02em;
	}
	.cta-box p {
		font-size: 1.1rem;
		opacity: 0.9;
		max-width: 500px;
		margin: 0 auto 2rem;
		line-height: 1.6;
	}
	.cta-box .btn-primary {
		background: white;
		color: #0d9488;
	}
	.cta-box .btn-primary::after {
		display: none;
	}
	.cta-box .btn-primary:hover {
		background: #f0fdfa;
		transform: translateY(-2px);
		box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
	}
	.cta-note {
		font-size: 0.85rem !important;
		opacity: 0.7 !important;
		margin-top: 1rem !important;
	}

	/* ===== WHATSAPP FLOAT ===== */
	.whatsapp-float {
		position: fixed;
		bottom: 1.5rem;
		right: 1.5rem;
		z-index: 50;
		width: 56px;
		height: 56px;
		border-radius: 50%;
		background: #25d366;
		display: flex;
		align-items: center;
		justify-content: center;
		box-shadow: 0 4px 16px rgba(37, 211, 102, 0.4);
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease;
	}
	.whatsapp-float:hover {
		transform: scale(1.1);
		box-shadow: 0 8px 24px rgba(37, 211, 102, 0.5);
	}

	/* ===== FOOTER ===== */
	.footer {
		background: #0f172a;
		color: #94a3b8;
		padding: 4rem 0 0;
	}
	.footer-inner {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 1.5rem;
		display: flex;
		justify-content: space-between;
		gap: 3rem;
		flex-wrap: wrap;
	}
	.footer-brand {
		max-width: 260px;
	}
	.footer-brand .logo {
		color: white;
		margin-bottom: 0.75rem;
	}
	.footer-brand p {
		font-size: 0.85rem;
		line-height: 1.6;
	}
	.footer-links {
		display: flex;
		gap: 3rem;
	}
	.footer-col h4 {
		color: white;
		font-size: 0.9rem;
		font-weight: 600;
		margin-bottom: 0.75rem;
	}
	.footer-col a {
		display: block;
		font-size: 0.85rem;
		color: #94a3b8;
		margin-bottom: 0.5rem;
		transition:
			color 0.2s,
			transform 0.2s;
	}
	.footer-col a:hover {
		color: white;
		transform: translateX(3px);
	}
	.footer-bottom {
		max-width: 1200px;
		margin: 0 auto;
		padding: 2rem 1.5rem;
		text-align: center;
		font-size: 0.8rem;
		border-top: 1px solid #1e293b;
		margin-top: 3rem;
	}

	/* ===== SHOWCASE ===== */
	.showcase-tabs {
		display: flex;
		gap: 1rem;
		justify-content: center;
		margin-bottom: 2.5rem;
		flex-wrap: wrap;
	}
	.showcase-tab-btn {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		background: white;
		border: 1px solid #e2e8f0;
		color: #475569;
		padding: 0.75rem 1.5rem;
		border-radius: 9999px;
		font-weight: 600;
		font-size: 0.95rem;
		cursor: pointer;
		transition: all 0.2s ease;
		box-shadow: 0 1px 2px rgba(0,0,0,0.05);
	}
	.showcase-tab-btn svg {
		flex-shrink: 0;
		opacity: 0.8;
	}
	.showcase-tab-btn:hover {
		color: #0d9488;
		border-color: #0d9488;
		background: #f0fdfa;
	}
	.showcase-tab-btn.active {
		background: #0d9488;
		color: white;
		border-color: #0d9488;
		box-shadow: 0 4px 12px rgba(13, 148, 136, 0.2);
	}
	.mockup-window {
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 16px;
		box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.08);
		overflow: hidden;
		max-width: 1000px;
		margin: 0 auto;
	}
	.mockup-header {
		background: #f8fafc;
		border-bottom: 1px solid #e2e8f0;
		padding: 0.75rem 1.25rem;
		display: flex;
		align-items: center;
		position: relative;
	}
	.mockup-dots {
		display: flex;
		gap: 6px;
		position: absolute;
		left: 1.25rem;
	}
	.mockup-dots .dot {
		width: 12px;
		height: 12px;
		border-radius: 50%;
		display: inline-block;
	}
	.mockup-dots .dot.red { background: #ef4444; }
	.mockup-dots .dot.yellow { background: #f59e0b; }
	.mockup-dots .dot.green { background: #10b981; }
	.mockup-address {
		background: #f1f5f9;
		border-radius: 6px;
		font-size: 0.8rem;
		color: #64748b;
		padding: 0.3rem 3rem;
		width: fit-content;
		margin: 0 auto;
		font-family: monospace;
	}
	.mockup-content {
		background: #f1f5f9;
		padding: 1.5rem;
		min-height: 480px;
	}

	/* --- Common Mockup Styles --- */
	.badge {
		display: inline-flex;
		padding: 0.25rem 0.6rem;
		border-radius: 100px;
		font-size: 0.75rem;
		font-weight: 600;
	}
	.badge-success {
		background: #ecfdf5;
		color: #047857;
	}
	.badge-info {
		background: #f0f9ff;
		color: #0369a1;
	}
	.badge-danger {
		background: #fef2f2;
		color: #b91c1c;
	}

	/* --- Expediente Tab Mockup --- */
	.mock-expediente,
	.mock-agenda,
	.mock-recetas,
	.mock-lista {
		animation: fade-up 0.4s ease-out forwards;
	}
	.mock-expediente {
		display: flex;
		gap: 1.5rem;
	}
	.mock-sidebar {
		width: 300px;
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		padding: 1.25rem;
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
		box-shadow: 0 1px 3px rgba(0,0,0,0.04);
		flex-shrink: 0;
	}
	.patient-avatar-box {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		border-bottom: 1px solid #f1f5f9;
		padding-bottom: 1rem;
	}
	.patient-avatar {
		width: 44px;
		height: 44px;
		border-radius: 50%;
		background: #ccfbf1;
		color: #0d9488;
		font-weight: 700;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 1.1rem;
	}
	.patient-info {
		display: flex;
		flex-direction: column;
	}
	.patient-info .p-name {
		font-weight: 700;
		color: #0f172a;
		font-size: 0.95rem;
	}
	.patient-info .p-meta {
		font-size: 0.75rem;
		color: #64748b;
	}
	.mock-patient-details {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
		font-size: 0.85rem;
		color: #334155;
	}
	.mock-patient-details strong {
		color: #475569;
	}
	.mock-vital-signs h4 {
		font-size: 0.85rem;
		color: #475569;
		font-weight: 700;
		margin-bottom: 0.75rem;
		text-transform: uppercase;
		letter-spacing: 0.05em;
	}
	.vital-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 0.75rem;
	}
	.vital-card {
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 8px;
		padding: 0.6rem;
		display: flex;
		flex-direction: column;
	}
	.vital-title {
		font-size: 0.7rem;
		color: #64748b;
	}
	.vital-val {
		font-size: 1rem;
		font-weight: 700;
		color: #0f172a;
		margin: 0.1rem 0;
	}
	.vital-unit {
		font-size: 0.65rem;
		color: #94a3b8;
	}
	.mock-main {
		flex: 1;
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		padding: 1.5rem;
		display: flex;
		flex-direction: column;
		gap: 1rem;
		box-shadow: 0 1px 3px rgba(0,0,0,0.04);
	}
	.mock-main-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		border-bottom: 1px solid #f1f5f9;
		padding-bottom: 0.75rem;
	}
	.mock-soap-fields {
		display: flex;
		flex-direction: column;
		gap: 0.85rem;
		flex: 1;
	}
	.soap-field {
		display: flex;
		flex-direction: column;
		gap: 0.4rem;
	}
	.soap-editor {
		border: 1px solid #cbd5e1;
		border-radius: 8px;
		padding: 0.75rem;
		font-size: 0.85rem;
		color: #334155;
		background: #fafbfc;
		min-height: 50px;
		line-height: 1.5;
	}
	.soap-editor--compact {
		min-height: 36px;
		padding: 0.5rem 0.75rem;
	}
	.soap-editor--tall {
		min-height: 90px;
		resize: vertical;
		overflow: auto;
	}
	.next-appt-input {
		border: 1px solid #cbd5e1;
		border-radius: 8px;
		padding: 0.5rem 0.75rem;
		background: #fafbfc;
		display: flex;
		align-items: center;
		gap: 0.5rem;
		font-size: 0.85rem;
		color: #334155;
	}
	.next-appt-input svg {
		flex-shrink: 0;
	}
	.mock-actions {
		display: flex;
		justify-content: flex-end;
		gap: 0.75rem;
		border-top: 1px solid #f1f5f9;
		padding-top: 1rem;
	}
	.btn-sm {
		padding: 0.5rem 1rem !important;
		font-size: 0.85rem !important;
		border-radius: 6px !important;
	}
	.btn-strong {
		background: #0d9488;
		color: white;
		box-shadow: 0 4px 14px rgba(13, 148, 136, 0.3);
	}
	.btn-strong:hover {
		background: #0f766e;
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(13, 148, 136, 0.4);
	}
	.btn-strong::after {
		display: none;
	}

	/* --- Agenda Tab Mockup --- */
	.mock-agenda {
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		padding: 1.5rem;
		box-shadow: 0 1px 3px rgba(0,0,0,0.02);
		overflow: hidden;
	}
	.agenda-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 1.25rem;
		gap: 1rem;
		flex-wrap: wrap;
	}
	.agenda-nav-buttons {
		display: flex;
		align-items: center;
		gap: 0.75rem;
	}
	.agenda-nav-buttons h4 {
		font-size: 1.05rem;
		color: #0f172a;
		font-weight: 700;
	}
	.agenda-btn {
		background: #f1f5f9;
		border: 1px solid #e2e8f0;
		color: #475569;
		width: 28px;
		height: 28px;
		border-radius: 6px;
		cursor: pointer;
		display: flex;
		align-items: center;
		justify-content: center;
		font-weight: 700;
	}
	.agenda-views {
		display: flex;
		background: #f1f5f9;
		padding: 0.2rem;
		border-radius: 8px;
		border: 1px solid #e2e8f0;
	}
	.agenda-view-btn {
		background: transparent;
		border: none;
		padding: 0.3rem 0.8rem;
		border-radius: 6px;
		font-size: 0.8rem;
		font-weight: 600;
		color: #64748b;
		cursor: pointer;
	}
	.agenda-view-btn.active {
		background: white;
		color: #0f172a;
		box-shadow: 0 1px 2px rgba(0,0,0,0.05);
	}
	.calendar-grid {
		border: 1px solid #e2e8f0;
		border-radius: 10px;
		overflow-x: auto;
		-webkit-overflow-scrolling: touch;
	}
	.calendar-grid-inner {
		min-width: 650px;
	}
	.calendar-header-cells {
		display: grid;
		grid-template-columns: 80px repeat(5, 1fr);
		background: #f8fafc;
		border-bottom: 1px solid #e2e8f0;
	}
	.time-col-header {
		padding: 0.75rem;
	}
	.day-col-header {
		padding: 0.75rem;
		text-align: center;
		font-size: 0.8rem;
		font-weight: 700;
		color: #475569;
		border-left: 1px solid #e2e8f0;
	}
	.day-col-header.active {
		background: #f0fdfa;
		color: #0d9488;
	}
	.calendar-body {
		display: flex;
		flex-direction: column;
	}
	.calendar-row {
		display: grid;
		grid-template-columns: 80px repeat(5, 1fr);
		border-bottom: 1px solid #f1f5f9;
		height: 90px;
	}
	.calendar-row:last-child {
		border-bottom: none;
	}
	.time-cell {
		padding: 0.5rem;
		font-size: 0.75rem;
		color: #94a3b8;
		text-align: right;
		font-weight: 500;
	}
	.calendar-cell {
		border-left: 1px solid #e2e8f0;
		position: relative;
		padding: 4px;
		background: white;
	}
	.calendar-row:nth-child(even) .calendar-cell {
		background: #fafbfc;
	}
	.appointment {
		position: absolute;
		left: 4px;
		right: 4px;
		border-radius: 6px;
		padding: 0.4rem;
		font-size: 0.75rem;
		display: flex;
		flex-direction: column;
		gap: 0.15rem;
		overflow: hidden;
		box-shadow: 0 2px 4px rgba(0,0,0,0.02);
		border-left: 3px solid;
		cursor: pointer;
		transition: transform 0.2s;
	}
	.appointment:hover {
		transform: scale(1.02);
		z-index: 10;
	}
	.appointment .app-time {
		font-weight: 500;
		opacity: 0.85;
	}
	.appointment .app-pat {
		font-weight: 700;
	}
	.app-completed {
		background: #f0fdf4;
		border-color: #10b981;
		color: #14532d;
	}
	.app-confirmed {
		background: #eff6ff;
		border-color: #3b82f6;
		color: #1e3a8a;
	}
	.app-pending {
		background: #fffbeb;
		border-color: #f59e0b;
		color: #78350f;
	}
	.app-active {
		background: #f0fdfa;
		border-color: #0d9488;
		color: #115e59;
		border-width: 1px 1px 1px 4px;
		box-shadow: 0 4px 12px rgba(13, 148, 136, 0.15);
	}
	.app-status-badge {
		font-size: 0.65rem;
		background: #0d9488;
		color: white;
		padding: 1px 6px;
		border-radius: 4px;
		width: fit-content;
		margin-top: 2px;
		font-weight: 600;
	}

	/* --- Recetas Tab Mockup --- */
	.mock-recetas {
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		padding: 1.5rem;
		box-shadow: 0 1px 3px rgba(0,0,0,0.02);
	}
	.receta-preview-container {
		display: flex;
		gap: 2rem;
		align-items: stretch;
	}
	.receta-paper {
		flex: 1.3;
		border: 1px dashed #cbd5e1;
		border-radius: 8px;
		padding: 2rem;
		background: #ffffff;
		box-shadow: 0 10px 25px rgba(0,0,0,0.02);
		position: relative;
	}
	.receta-paper::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		height: 4px;
		background: #0d9488;
		border-radius: 8px 8px 0 0;
	}
	.receta-header {
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
		gap: 1rem;
	}
	.clinic-logo-area {
		display: flex;
		gap: 0.75rem;
		align-items: center;
	}
	.clinic-logo-area h4 {
		font-size: 1rem;
		color: #0f172a;
		font-weight: 700;
		margin: 0;
	}
	.clinic-logo-area span {
		font-size: 0.75rem;
		color: #64748b;
		display: block;
	}
	.clinic-contact-area {
		text-align: right;
		display: flex;
		flex-direction: column;
		font-size: 0.75rem;
		color: #64748b;
	}
	.receta-meta {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}
	.receta-meta .meta-row {
		display: flex;
		justify-content: space-between;
		font-size: 0.8rem;
		color: #334155;
	}
	.receta-body {
		padding: 0.5rem 0 1rem;
		position: relative;
		min-height: 180px;
	}
	.rx-symbol {
		font-size: 2.25rem;
		font-weight: 800;
		color: #0d9488;
		font-style: italic;
		line-height: 1;
		margin-bottom: 0.75rem;
	}
	.medications-list {
		padding-left: 1.25rem;
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}
	.medications-list li {
		font-size: 0.85rem;
		color: #0f172a;
	}
	.medications-list li strong {
		color: #0f172a;
		font-size: 0.9rem;
	}
	.medications-list li p {
		margin-top: 0.15rem;
		color: #475569;
		font-size: 0.8rem;
	}
	.receta-footer {
		display: flex;
		justify-content: flex-end;
		margin-top: 2rem;
	}
	.signature-line {
		display: flex;
		flex-direction: column;
		align-items: center;
		width: 180px;
		position: relative;
	}
	.stamp-simulated {
		border: 2px double #1e3a8a;
		color: #1e3a8a;
		font-size: 0.65rem;
		font-weight: 700;
		padding: 0.4rem 0.6rem;
		border-radius: 6px;
		text-align: center;
		display: flex;
		flex-direction: column;
		opacity: 0.65;
		transform: rotate(-3deg);
		position: absolute;
		top: -45px;
		background: rgba(255,255,255,0.9);
	}
	.sig-label {
		border-top: 1px solid #94a3b8;
		width: 100%;
		text-align: center;
		padding-top: 0.25rem;
		font-size: 0.7rem;
		color: #64748b;
	}
	.receta-actions-pane {
		flex: 0.7;
		display: flex;
		flex-direction: column;
		justify-content: center;
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 8px;
		padding: 1.5rem;
	}
	.receta-actions-pane h4 {
		font-size: 1rem;
		color: #0f172a;
		font-weight: 700;
		margin-bottom: 0.5rem;
	}
	.receta-actions-pane p {
		font-size: 0.8rem;
		color: #64748b;
		line-height: 1.5;
		margin-bottom: 1.5rem;
	}
	.action-buttons-group {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	/* --- Lista de Espera Tab Mockup --- */
	.mock-lista {
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		padding: 1.5rem;
		box-shadow: 0 1px 3px rgba(0,0,0,0.02);
	}
	.lista-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 1.25rem;
		gap: 1rem;
		flex-wrap: wrap;
	}
	.lista-header h3 {
		font-size: 1.1rem;
		color: #0f172a;
		font-weight: 700;
	}
	.lista-stats {
		display: flex;
		gap: 1.5rem;
		margin-bottom: 1.5rem;
		flex-wrap: wrap;
	}
	.l-stat {
		flex: 1;
		min-width: 120px;
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 8px;
		padding: 0.75rem;
		text-align: center;
	}
	.l-stat-val {
		display: block;
		font-size: 1.25rem;
		font-weight: 800;
		color: #0d9488;
	}
	.l-stat-lbl {
		font-size: 0.75rem;
		color: #64748b;
		font-weight: 500;
	}
	.badge-waiting {
		background: #f1f5f9;
		color: #475569;
	}
	.table-action-btn {
		border: 1px solid;
		padding: 0.3rem 0.75rem;
		border-radius: 6px;
		font-size: 0.75rem;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.2s;
	}
	.complete-btn {
		background: white;
		border-color: #0d9488;
		color: #0d9488;
	}
	.complete-btn:hover {
		background: #0d9488;
		color: white;
	}
	.call-btn {
		background: #0d9488;
		border-color: #0d9488;
		color: white;
		box-shadow: 0 2px 4px rgba(13, 148, 136, 0.1);
	}
	.call-btn:hover {
		background: #0f766e;
		border-color: #0f766e;
	}

	/* --- Enhanced Real-UI Mockup Styles --- */
	.mock-patient-chips {
		display: flex;
		gap: 0.45rem;
		flex-wrap: wrap;
	}
	.p-chip {
		background: #f1f5f9;
		color: #334155;
		font-size: 0.72rem;
		padding: 0.25rem 0.55rem;
		border-radius: 6px;
	}
	.mock-alergias-box {
		background: #fef2f2;
		border: 1px solid #fecaca;
		color: #b91c1c;
		font-size: 0.78rem;
		padding: 0.45rem 0.65rem;
		border-radius: 8px;
	}
	.mock-antecedentes-box {
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 8px;
		padding: 0.6rem 0.7rem;
		display: flex;
		flex-direction: column;
		gap: 0.4rem;
	}
	.mock-section-head {
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-size: 0.75rem;
		font-weight: 700;
		color: #475569;
		text-transform: uppercase;
		letter-spacing: 0.04em;
	}
	.blood-badge {
		background: #fee2e2;
		color: #b91c1c;
		font-size: 0.68rem;
		font-weight: 700;
		padding: 0.1rem 0.45rem;
		border-radius: 100px;
	}
	.mock-chip-row {
		display: flex;
		gap: 0.35rem;
		flex-wrap: wrap;
	}
	.ant-chip {
		background: #e0f2fe;
		color: #0369a1;
		font-size: 0.7rem;
		font-weight: 600;
		padding: 0.15rem 0.5rem;
		border-radius: 100px;
	}
	.ant-med {
		font-size: 0.72rem;
		color: #475569;
	}
	.vital-card--imc {
		background: #fffbeb;
		border-color: #fde68a;
	}
	.vital-card--imc .vital-unit {
		color: #b45309;
		font-weight: 600;
	}
	.mock-hist-mini {
		border-top: 1px solid #f1f5f9;
		padding-top: 0.75rem;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}
	.mock-hist-mini h4 {
		font-size: 0.75rem;
		color: #475569;
		text-transform: uppercase;
		letter-spacing: 0.04em;
	}
	.mini-row {
		display: flex;
		justify-content: space-between;
		font-size: 0.76rem;
		font-weight: 600;
		color: #0f172a;
	}
	.mini-rel {
		color: #0369a1;
		font-size: 0.68rem;
	}
	.mini-desc {
		font-size: 0.72rem;
		color: #64748b;
	}
	.mini-link {
		font-size: 0.74rem;
		font-weight: 600;
		color: #0d9488;
		margin-top: 0.2rem;
	}
	.mock-sala-tabs {
		display: flex;
		gap: 0.25rem;
		flex-wrap: wrap;
	}
	.sala-tab {
		border: none;
		background: transparent;
		color: #64748b;
		font-size: 0.82rem;
		font-weight: 600;
		padding: 0.45rem 0.8rem;
		border-radius: 8px;
		cursor: pointer;
		transition:
			background 0.2s,
			color 0.2s;
	}
	.sala-tab:hover {
		background: #f1f5f9;
		color: #0f172a;
	}
	.sala-tab.active {
		background: #ccfbf1;
		color: #0f766e;
	}
	.soap-label {
		font-size: 0.8rem;
		font-weight: 600;
		color: #475569;
	}
	.soap-label-row {
		display: flex;
		justify-content: space-between;
		align-items: center;
	}
	.cal-check {
		font-size: 0.72rem;
		color: #64748b;
	}
	.mock-soap-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 0.85rem;
		flex: 1;
	}
	.mock-vitales-form {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 0.75rem;
		flex: 1;
		align-content: start;
	}
	.vital-input-card {
		background: #f8fafc;
		border: 1px solid #cbd5e1;
		border-radius: 8px;
		padding: 0.65rem 0.85rem;
		display: flex;
		flex-direction: column;
		gap: 0.2rem;
	}
	.vital-input-card span {
		font-size: 0.72rem;
		color: #64748b;
	}
	.vital-input-card strong {
		font-size: 1rem;
		color: #0f172a;
	}
	.imc-live-pill {
		grid-column: 1 / -1;
		background: #fffbeb;
		border: 1px solid #fde68a;
		color: #92400e;
		font-size: 0.82rem;
		padding: 0.5rem 0.85rem;
		border-radius: 8px;
		width: fit-content;
	}
	.mock-archivos-list {
		display: flex;
		flex-direction: column;
		gap: 0.65rem;
		flex: 1;
	}
	.archivo-card {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.75rem;
		border: 1px solid #e2e8f0;
		border-radius: 8px;
		background: #f8fafc;
	}
	.archivo-card strong {
		display: block;
		font-size: 0.85rem;
		color: #0f172a;
	}
	.archivo-card small {
		font-size: 0.74rem;
		color: #64748b;
	}
	.archivo-badge {
		font-size: 0.68rem;
		font-weight: 800;
		padding: 0.35rem 0.5rem;
		border-radius: 6px;
		color: #fff;
	}
	.archivo-badge.pdf {
		background: #dc2626;
	}
	.archivo-badge.img {
		background: #0d9488;
	}
	.agenda-btn-today {
		width: auto;
		padding: 0 0.65rem;
		font-size: 0.75rem;
	}
	.agenda-legend-row {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		flex-wrap: wrap;
	}
	.leg-dot {
		display: inline-flex;
		align-items: center;
		gap: 0.35rem;
		font-size: 0.74rem;
		color: #475569;
		font-weight: 500;
	}
	.leg-dot i {
		width: 8px;
		height: 8px;
		border-radius: 50%;
		display: inline-block;
	}
	.agenda-booking-bar {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		flex-wrap: wrap;
		background: #f0fdfa;
		border: 1px solid #ccfbf1;
		border-radius: 8px;
		padding: 0.45rem 0.75rem;
		margin-bottom: 1rem;
		font-size: 0.76rem;
		color: #0f766e;
	}
	.agenda-booking-bar code {
		font-family: monospace;
		font-weight: 600;
		color: #0d9488;
	}
	.rx-template-bar {
		display: flex;
		align-items: center;
		gap: 0.45rem;
		flex-wrap: wrap;
		margin-bottom: 1rem;
	}
	.rx-tpl-label {
		font-size: 0.78rem;
		font-weight: 700;
		color: #475569;
	}
	.rx-tpl-pill {
		border: 1px solid #cbd5e1;
		background: #ffffff;
		color: #334155;
		font-size: 0.75rem;
		font-weight: 600;
		padding: 0.28rem 0.75rem;
		border-radius: 100px;
		cursor: pointer;
	}
	.rx-tpl-pill.active {
		background: #0d9488;
		border-color: #0d9488;
		color: #ffffff;
	}
	.rx-tpl-more {
		font-size: 0.72rem;
		color: #64748b;
		margin-left: 0.25rem;
	}
	.rx-hd-moderna {
		background: #0d9488;
		color: #ffffff;
		margin: -2rem -2rem 1rem;
		padding: 1.25rem 2rem;
		border-radius: 8px 8px 0 0;
	}
	.rx-hd-moderna h4,
	.rx-hd-moderna span {
		color: #ffffff !important;
	}
	.rx-hd-moderna .rx-logo-tile {
		background: #ffffff;
		padding: 4px;
		border-radius: 8px;
		display: flex;
	}
	.rx-hd-clasica {
		border-bottom: 2px solid #0d9488;
		padding-bottom: 0.85rem;
		margin-bottom: 1rem;
	}
	.rx-hd-minimalista {
		border-bottom: 1px solid #e2e8f0;
		padding-bottom: 0.75rem;
		margin-bottom: 1rem;
	}
	.rx-meta-moderna {
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 8px;
		padding: 0.65rem 0.85rem;
		margin-bottom: 0.75rem;
	}
	.rx-meta-clasica,
	.rx-meta-minimalista {
		border-bottom: 1px dashed #cbd5e1;
		padding-bottom: 0.65rem;
		margin-bottom: 0.75rem;
	}
	.rx-meds-moderna {
		list-style: none;
		padding-left: 0;
		gap: 0.65rem;
	}
	.rx-meds-moderna li {
		background: #f8fafc;
		border-left: 3px solid #0d9488;
		border-radius: 6px;
		padding: 0.55rem 0.85rem;
	}
	.rx-footer-dual {
		justify-content: space-between;
		align-items: flex-end;
		gap: 1rem;
	}
	.sig-script {
		font-style: italic;
		font-family: Georgia, serif;
		font-size: 1.05rem;
		color: #1e293b;
		margin-bottom: 0.25rem;
	}
	.rx-spec-chips {
		display: flex;
		flex-wrap: wrap;
		gap: 0.35rem;
		margin-bottom: 1rem;
	}
	.rx-spec-chips span {
		background: #e2e8f0;
		color: #334155;
		font-size: 0.7rem;
		font-weight: 600;
		padding: 0.2rem 0.5rem;
		border-radius: 6px;
	}
	.lista-group {
		margin-top: 1rem;
		display: flex;
		flex-direction: column;
		gap: 0.55rem;
	}
	.lista-group-title {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		font-size: 0.78rem;
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 0.04em;
		color: #475569;
	}
	.group-dot {
		width: 8px;
		height: 8px;
		border-radius: 50%;
	}
	.dot-live {
		background: #0d9488;
	}
	.dot-wait {
		background: #94a3b8;
	}
	.queue-card {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 1rem;
		flex-wrap: wrap;
		background: #ffffff;
		border: 1px solid #e2e8f0;
		border-radius: 10px;
		padding: 0.85rem 1rem;
	}
	.queue-card--live {
		background: #f0fdfa;
		border-color: #99f6e4;
	}
	.queue-main {
		display: flex;
		align-items: flex-start;
		gap: 0.6rem;
	}
	.drag-grip {
		color: #94a3b8;
		font-size: 1rem;
		line-height: 1.2;
		user-select: none;
	}
	.queue-main strong {
		display: block;
		color: #0f172a;
		font-size: 0.92rem;
	}
	.q-sub {
		display: block;
		font-size: 0.76rem;
		color: #64748b;
		margin-top: 0.1rem;
	}
	.q-tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		margin-top: 0.4rem;
		align-items: center;
	}
	.q-vitals {
		background: #ecfdf5;
		border: 1px solid #a7f3d0;
		color: #047857;
		font-size: 0.7rem;
		font-weight: 600;
		padding: 0.18rem 0.5rem;
		border-radius: 100px;
	}
	.queue-actions {
		display: flex;
		gap: 0.45rem;
		flex-wrap: wrap;
	}
	.vital-btn {
		background: #f8fafc;
		border-color: #cbd5e1;
		color: #334155;
	}
	.vital-btn:hover {
		border-color: #0d9488;
		color: #0d9488;
	}

	/* ===== RESPONSIVE ===== */
	@media (max-width: 900px) {
		.features-grid {
			grid-template-columns: repeat(2, 1fr);
		}
		.hero-inner h1 {
			font-size: 2.5rem;
		}
	}
	@media (max-width: 768px) {
		.mock-expediente {
			flex-direction: column;
		}
		.mock-sidebar {
			width: 100%;
		}
		.mock-soap-grid,
		.mock-vitales-form {
			grid-template-columns: 1fr;
		}
		.receta-preview-container {
			flex-direction: column;
		}
		.receta-paper {
			width: 100%;
		}
		.nav-links {
			display: none;
			position: fixed;
			top: 0;
			left: 0;
			right: 0;
			bottom: 0;
			background: white;
			flex-direction: column;
			justify-content: center;
			gap: 1.5rem;
			font-size: 1.2rem;
			z-index: 99;
		}
		.nav-links.open {
			display: flex;
		}
		.hamburger {
			display: flex;
			z-index: 100;
		}
		.steps {
			flex-direction: column;
		}
		.step-arrow {
			transform: rotate(90deg);
		}
		.pricing-grid {
			flex-direction: column;
			align-items: center;
		}
		.pricing-card {
			width: 100%;
			max-width: 400px;
		}
		.addon-card {
			padding: 1.5rem;
		}
		.addon-header-row {
			flex-direction: column;
			gap: 1rem;
		}
		.addon-price-box {
			width: 100%;
			text-align: left;
		}
		.addon-bullets {
			grid-template-columns: 1fr;
		}
		.addon-actions {
			flex-direction: column;
		}
		.addon-actions .btn {
			justify-content: center;
			width: 100%;
		}
		.hero-inner h1 {
			font-size: 2rem;
		}
		.hero-stats {
			gap: 1.5rem;
		}
		.section-title {
			font-size: 1.75rem;
		}
	}
	@media (max-width: 600px) {
		.features-grid {
			grid-template-columns: 1fr;
		}
		.hero-actions {
			flex-direction: column;
			align-items: stretch;
		}
		.btn {
			justify-content: center;
		}
	}
</style>
