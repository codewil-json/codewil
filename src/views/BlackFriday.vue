<template>
  <div class="black-friday-page">
    <section class="campaign-hero">
      <div class="container hero-layout">
        <div class="hero-copy">
          <p class="campaign-kicker">
            <span class="kicker-mark" aria-hidden="true"></span>
            Black Friday <span aria-hidden="true">/</span> CodeWil
          </p>
          <h1>
            Sua próxima ideia
            <span>merece sair do papel.</span>
          </h1>
          <p class="hero-description">
            Aproveite a campanha para planejar seu próximo passo digital.
            Conte o que seu negócio precisa e descubra as condições disponíveis
            para o seu projeto.
          </p>
          <div class="hero-actions">
            <RouterLink class="campaign-button" to="/black-november#pre-orcamento">
              Solicitar pré-orçamento
              <component :is="'ion-icon'" :icon="arrowForwardOutline" aria-hidden="true" />
            </RouterLink>
            <a class="text-link" href="#solucoes">Explorar soluções</a>
          </div>
          <p class="hero-note">
            Atendimento personalizado e sem compromisso.
          </p>
        </div>

        <div class="campaign-art">
          <div class="portrait-frame">
            <img
              src="/img/wilson-acioli-black-friday.jpg"
              alt="Wilson Acioli, desenvolvedor Full Stack"
              fetchpriority="high"
            >
            <span class="portrait-index">CW / 01</span>
            <div class="portrait-caption">
              <span>Seu projeto começa com uma conversa</span>
              <strong>Wilson Acioli <span>·</span> CodeWil</strong>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="solucoes" class="solutions-section">
      <div class="container">
        <div class="section-heading">
          <p class="section-kicker">O que podemos criar juntos</p>
          <h2>Soluções para sua próxima fase</h2>
          <p>
            Da primeira presença online à automação de processos, cada projeto
            começa entendendo o que faz sentido para o seu negócio.
          </p>
        </div>

        <div class="solutions-grid">
          <article class="solution-card">
            <span class="solution-index">01</span>
            <component :is="'ion-icon'" :icon="globeOutline" aria-hidden="true" />
            <h3>Presença digital</h3>
            <p>Sites institucionais e lojas virtuais para apresentar sua marca e seus serviços.</p>
          </article>
          <article class="solution-card">
            <span class="solution-index">02</span>
            <component :is="'ion-icon'" :icon="layersOutline" aria-hidden="true" />
            <h3>Sistemas web</h3>
            <p>Plataformas e ferramentas web pensadas para resolver desafios do dia a dia.</p>
          </article>
          <article class="solution-card">
            <span class="solution-index">03</span>
            <component :is="'ion-icon'" :icon="flashOutline" aria-hidden="true" />
            <h3>Automações</h3>
            <p>Integrações para reduzir tarefas manuais e conectar seus processos.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="campaign-cta">
      <div class="container cta-content">
        <div>
          <p class="section-kicker">Vamos tirar sua ideia do papel?</p>
          <h2>O primeiro passo é uma boa conversa.</h2>
          <p>Explique seu desafio e receba um pré-orçamento personalizado.</p>
        </div>
        <RouterLink class="campaign-button" to="/black-november#pre-orcamento">
          Conversar sobre meu projeto
          <component :is="'ion-icon'" :icon="arrowForwardOutline" aria-hidden="true" />
        </RouterLink>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { RouterLink } from 'vue-router';
import {
  arrowForwardOutline,
  flashOutline,
  globeOutline,
  layersOutline,
} from 'ionicons/icons';
import useSeo from '@/composables/useSeo';

useSeo(
  'Black Friday | Projetos digitais — CodeWil',
  'Conheça soluções digitais para o seu negócio e solicite um pré-orçamento personalizado para a Black Friday CodeWil.',
  '/black-friday',
);
</script>

<style scoped>
.black-friday-page {
  --campaign-accent: #a3e50a;
  --campaign-glow: rgba(163, 229, 10, 0.12);
  overflow: hidden;
}

.campaign-hero {
  position: relative;
  isolation: isolate;
  padding: clamp(64px, 8vw, 104px) 0 clamp(76px, 9vw, 118px);
  background:
    radial-gradient(ellipse at 76% 45%, var(--campaign-glow), transparent 38%),
    linear-gradient(145deg, var(--page), var(--surface-soft));
}

.campaign-hero::before {
  position: absolute;
  z-index: -1;
  inset: 0;
  background-image:
    linear-gradient(
      to right,
      color-mix(in srgb, var(--border) 42%, transparent) 1px,
      transparent 1px
    ),
    linear-gradient(
      to bottom,
      color-mix(in srgb, var(--border) 42%, transparent) 1px,
      transparent 1px
    );
  background-position: center center;
  background-size: 56px 56px;
  content: "";
  mask-image: linear-gradient(to bottom, black 0%, rgba(0, 0, 0, 0.78) 55%, transparent 100%);
  pointer-events: none;
}

.hero-layout {
  display: grid;
  align-items: center;
  gap: clamp(42px, 8vw, 108px);
  grid-template-columns: minmax(0, 1fr) minmax(320px, 0.82fr);
}

.hero-copy {
  position: relative;
  z-index: 1;
}

.campaign-kicker,
.section-kicker {
  margin: 0;
  color: var(--campaign-accent);
  font-family: "DM Mono", monospace;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.kicker-mark {
  display: inline-block;
  width: 7px;
  height: 7px;
  margin-right: 7px;
  border-radius: 50%;
  background: var(--campaign-accent);
  box-shadow: 0 0 14px var(--campaign-accent);
  vertical-align: 1px;
}

.campaign-kicker > span:last-child {
  padding-inline: 5px;
  color: var(--subtle);
}

.hero-copy h1 {
  max-width: 650px;
  margin: 22px 0;
  font-size: clamp(42px, 5.8vw, 72px);
  letter-spacing: -0.055em;
  line-height: 1.02;
}

.hero-copy h1 span {
  display: block;
  color: var(--campaign-accent);
}

.hero-description {
  max-width: 510px;
  margin: 0;
  color: var(--muted);
  font-size: clamp(15px, 1.5vw, 17px);
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 24px;
  margin-top: 30px;
}

.campaign-button {
  display: inline-flex;
  min-height: 52px;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 0 22px;
  border: 1px solid var(--campaign-accent);
  border-radius: 4px;
  background: var(--campaign-accent);
  color: #12190a;
  font-size: 13px;
  font-weight: 800;
  transition: background-color 160ms ease, transform 160ms ease;
}

.campaign-button:hover {
  transform: translateY(-2px);
  background: #b7f52a;
}

.campaign-button ion-icon {
  font-size: 18px;
}

.text-link {
  color: var(--muted);
  font-size: 13px;
  font-weight: 700;
  text-decoration: underline;
  text-decoration-color: var(--border);
  text-underline-offset: 5px;
}

.text-link:hover {
  color: var(--text);
}

.hero-note {
  margin: 17px 0 0;
  color: var(--subtle);
  font-size: 11px;
}

.campaign-art {
  position: relative;
  padding: 18px 22px 26px 0;
}

.portrait-frame {
  position: relative;
  width: 100%;
  max-width: 430px;
  aspect-ratio: 0.86;
  margin-left: auto;
  overflow: hidden;
  border: 1px solid var(--border);
  background: var(--surface-raised);
  box-shadow: 24px 24px 0 color-mix(in srgb, var(--campaign-accent) 15%, transparent);
}

.portrait-frame::after {
  position: absolute;
  inset: 35% 0 0;
  background: linear-gradient(transparent, rgba(5, 8, 6, 0.86));
  content: "";
  pointer-events: none;
}

.portrait-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 38%;
  transition: transform 500ms cubic-bezier(0.2, 0.7, 0.2, 1);
}

.portrait-frame:hover img {
  transform: scale(1.035);
}

.portrait-index {
  position: absolute;
  z-index: 1;
  top: 18px;
  left: 18px;
  padding: 5px 8px;
  border: 1px solid rgba(255, 255, 255, 0.28);
  background: rgba(12, 16, 14, 0.6);
  color: #fff;
  font-family: "DM Mono", monospace;
  font-size: 10px;
  letter-spacing: 0.08em;
}

.portrait-caption {
  position: absolute;
  z-index: 1;
  right: 22px;
  bottom: 20px;
  left: 22px;
  display: flex;
  flex-direction: column;
  gap: 5px;
  color: #fff;
}

.portrait-caption > span {
  color: rgba(255, 255, 255, 0.72);
  font-family: "DM Mono", monospace;
  font-size: 10px;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.portrait-caption strong {
  font-size: 19px;
  letter-spacing: -0.03em;
}

.portrait-caption strong span {
  color: var(--campaign-accent);
}

.solutions-section {
  padding: clamp(68px, 9vw, 108px) 0;
  border-top: 1px solid var(--border);
  background: var(--page);
}

.section-heading {
  max-width: 640px;
  margin-bottom: 36px;
}

.section-heading h2,
.cta-content h2 {
  margin: 12px 0;
  font-size: clamp(28px, 4vw, 42px);
  letter-spacing: -0.06em;
  line-height: 1.12;
}

.section-heading > p:last-child,
.cta-content > div > p:last-child {
  max-width: 590px;
  margin: 0;
  color: var(--muted);
  font-size: 14px;
}

.solutions-grid {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.solution-card {
  position: relative;
  min-height: 220px;
  padding: 27px;
  border: 1px solid var(--border);
  border-radius: 3px;
  background: linear-gradient(145deg, var(--surface), var(--page));
  transition: border-color 160ms ease, transform 160ms ease;
}

.solution-card:hover {
  transform: translateY(-4px);
  border-color: color-mix(in srgb, var(--campaign-accent) 60%, var(--border));
}

.solution-index {
  position: absolute;
  top: 24px;
  right: 24px;
  color: var(--subtle);
  font-family: "DM Mono", monospace;
  font-size: 11px;
}

.solution-card ion-icon {
  width: 25px;
  height: 25px;
  color: var(--campaign-accent);
  font-size: 25px;
}

.solution-card h3 {
  margin: 22px 0 8px;
  font-size: 17px;
  letter-spacing: -0.03em;
}

.solution-card p {
  margin: 0;
  color: var(--muted);
  font-size: 12px;
  line-height: 1.7;
}

.campaign-cta {
  padding: 52px 0;
  border-top: 1px solid var(--border);
  background:
    radial-gradient(ellipse at 90% 50%, var(--campaign-glow), transparent 38%),
    var(--surface-soft);
}

.cta-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 32px;
}

.cta-content h2 {
  margin-bottom: 8px;
  font-size: clamp(24px, 3vw, 34px);
}

.cta-content > .campaign-button {
  flex: 0 0 auto;
}

@media (max-width: 760px) {
  .campaign-hero {
    padding-top: 58px;
  }

  .hero-layout {
    gap: 38px;
    grid-template-columns: 1fr;
  }

  .campaign-art {
    width: min(100%, 480px);
    margin-inline: auto;
    padding: 0 12px 14px 0;
  }

  .portrait-frame {
    max-width: 100%;
    aspect-ratio: 1.08;
  }

  .solutions-grid {
    grid-template-columns: 1fr;
  }

  .solution-card {
    min-height: 0;
  }

  .cta-content {
    align-items: flex-start;
    flex-direction: column;
  }
}

@media (max-width: 520px) {
  .hero-actions {
    align-items: flex-start;
    flex-direction: column;
    gap: 17px;
  }

  .campaign-button {
    width: 100%;
  }

  .campaign-art {
    min-height: 290px;
  }

  .portrait-caption strong {
    font-size: 17px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
