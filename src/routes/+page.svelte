<script lang="ts">
  import { spring } from 'svelte/motion';
  import { onMount } from 'svelte';

  // Parallax mouse
  const mouseX = spring(0, { stiffness: 0.08, damping: 0.25 });
  const mouseY = spring(0, { stiffness: 0.08, damping: 0.25 });

  // Position du curseur pour les papillons
  let cursorX = 0;
  let cursorY = 0;

  function handleMouse(e: MouseEvent) {
    const { innerWidth, innerHeight } = window;
    mouseX.set((e.clientX - innerWidth / 2));
    mouseY.set((e.clientY - innerHeight / 2));
    
    cursorX = e.clientX;
    cursorY = e.clientY;
  }

  // Papillons - positions et comportements aléatoires
  let butterflies = [
    { id: 1, x: 0, y: 0, targetX: 0, targetY: 0, wanderAngle: 0, nextWanderTime: 0, angle: 0 },
    { id: 2, x: 0, y: 0, targetX: 0, targetY: 0, wanderAngle: Math.PI / 2, nextWanderTime: 500, angle: 0 },
    { id: 3, x: 0, y: 0, targetX: 0, targetY: 0, wanderAngle: Math.PI, nextWanderTime: 1000, angle: 0 },
    { id: 4, x: 0, y: 0, targetX: 0, targetY: 0, wanderAngle: 3 * Math.PI / 2, nextWanderTime: 1500, angle: 0 }
  ];

  let time = 0;

  // Section scroll
  let visible = false;
  let scrollMouseX = 0;
  let scrollMouseY = 0;

  function handleScrollMouse(e: MouseEvent) {
    const rect = e.currentTarget.getBoundingClientRect();
    scrollMouseX = (e.clientX - rect.left - rect.width / 2) / 20;
    scrollMouseY = (e.clientY - rect.top - rect.height / 2) / 20;
  }

  function scrollToSection() {
    document.querySelector('#sectionScroll')?.scrollIntoView({ 
      behavior: 'smooth',
      block: 'start'
    });
  }

  onMount(() => {
    // Initialiser les positions des papillons autour du curseur
    butterflies = butterflies.map(b => ({
      ...b,
      x: cursorX,
      y: cursorY,
      targetX: cursorX,
      targetY: cursorY
    }));

    // Animation des papillons
    const anim = setInterval(() => {
      time += 50;
      
      butterflies = butterflies.map(b => {
        const radius = 120;
        
        if (time >= b.nextWanderTime) {
          b.wanderAngle += (Math.random() - 0.5) * Math.PI;
          b.nextWanderTime = time + 1000 + Math.random() * 2000;
        }
        
        const offsetX = Math.cos(b.wanderAngle) * radius + (Math.random() - 0.5) * 40;
        const offsetY = Math.sin(b.wanderAngle) * radius + (Math.random() - 0.5) * 40;
        
        b.targetX = cursorX + offsetX;
        b.targetY = cursorY + offsetY;
        
        const dx = b.targetX - b.x;
        const dy = b.targetY - b.y;
        const distance = Math.sqrt(dx * dx + dy * dy);
        
        const speed = 0.05 + Math.min(distance / 1000, 0.1);
        
        const wavyOffset = Math.sin(time / 200 + b.id) * 3;
        const newX = b.x + dx * speed;
        const newY = b.y + dy * speed + wavyOffset;
        
        const angle = Math.atan2(dy, dx) * (180 / Math.PI);
        
        return {
          ...b,
          x: newX,
          y: newY,
          angle
        };
      });
    }, 50);

    // Observer pour la section scroll
    const observer = new IntersectionObserver(([entry]) => {
      visible = entry.isIntersecting;
    }, { threshold: 0.2 });
    
    const section = document.querySelector('#sectionScroll');
    if (section) observer.observe(section);
    
    return () => {
      clearInterval(anim);
      observer.disconnect();
    };
  });
</script>

<section class="hero" on:mousemove={handleMouse}>
  <div class="bg" style="transform: translate(calc({$mouseX}*0.01px), calc({$mouseY}*0.01px))">
    <div class="gradient"></div>
  </div>

  <div class="plants-container" style="transform: translate(calc({$mouseX}*0.03px), calc({$mouseY}*0.03px))">
    <img class="plant left" src="/philodendron-left.png" alt="Philodendron gauche"/>
    <img class="plant right" src="/philodendron-right.png" alt="Philodendron droite"/>
  </div>

  <div class="leaves-container" style="transform: translate(calc({$mouseX}*0.05px), calc({$mouseY}*0.05px))">
    <img class="leaf left" src="/monstera-left.png" alt="Monstera gauche"/>
    <img class="leaf right" src="/monstera-right.png" alt="Monstera droite"/>
  </div>

  <div class="content-container" style="transform: translate(calc({$mouseX}*0.02px), calc({$mouseY}*0.02px))">
    <div class="content">
      <h1 class="title">Découvrez votre <span class="gradient-text">potentiel intérieur</span></h1>
      <p class="subtitle">Transformez votre stress en sérénité</p>
      <button class="cta" on:click={scrollToSection}>Commencer mon voyage</button>
    </div>
  </div>

  <div class="butterflies-container">
    {#each butterflies as b}
      <span 
        class="butterfly" 
        style="left: {b.x}px; top: {b.y}px; transform: translate(-50%, -50%) rotate({b.angle}deg);"
      >
        🦋
      </span>
    {/each}
  </div>
</section>

<section id="sectionScroll" class:visible on:mousemove={handleScrollMouse}>
  <div class="layer-bg" style="transform: translate({scrollMouseX * 0.5}px, {scrollMouseY * 0.5}px)"></div>
  
  <div class="scroll-content" style="transform: translate({scrollMouseX}px, {scrollMouseY}px)">
    <h2 class="scroll-title">
      L'harmonie commence <span class="zen-text">ici</span>
    </h2>
    
    <div class="features">
      <div class="feature-card" style="transform: translate({scrollMouseX * 1.5}px, {scrollMouseY * 1.5}px)">
        <div class="icon">🧘</div>
        <h3>Méditation guidée</h3>
        <p>Des séances personnalisées pour retrouver votre équilibre intérieur</p>
      </div>
      
      <div class="feature-card" style="transform: translate({scrollMouseX * 1.2}px, {scrollMouseY * 1.2}px)">
        <div class="icon">🌿</div>
        <h3>Respiration consciente</h3>
        <p>Techniques ancestrales pour apaiser votre esprit</p>
      </div>
      
      <div class="feature-card" style="transform: translate({scrollMouseX * 1.8}px, {scrollMouseY * 1.8}px)">
        <div class="icon">✨</div>
        <h3>Transformation personnelle</h3>
        <p>Un accompagnement sur mesure vers votre meilleur vous-même</p>
      </div>
    </div>

    <div class="image-gallery">
      <div class="gallery-item" style="transform: translate({-scrollMouseX * 2}px, {scrollMouseY * 1.5}px)">
        <div class="placeholder-img nature">🌸</div>
        <p class="caption">Reconnectez-vous à la nature</p>
      </div>
      <div class="gallery-item" style="transform: translate({scrollMouseX * 2}px, {-scrollMouseY * 1.5}px)">
        <div class="placeholder-img peace">☮️</div>
        <p class="caption">Trouvez la paix intérieure</p>
      </div>
      <div class="gallery-item" style="transform: translate({-scrollMouseX * 1.5}px, {-scrollMouseY * 2}px)">
        <div class="placeholder-img lotus">🪷</div>
        <p class="caption">Éveillez votre conscience</p>
      </div>
    </div>
  </div>

  {#each Array(30) as _, i}
    <span class="particule" style="--i:{i}"></span>
  {/each}

  <div class="floating-elements">
    <span class="float-icon" style="left: 10%; top: 20%; animation-delay: 0s;">🍃</span>
    <span class="float-icon" style="left: 85%; top: 15%; animation-delay: 2s;">🌺</span>
    <span class="float-icon" style="left: 15%; top: 70%; animation-delay: 4s;">🦋</span>
    <span class="float-icon" style="left: 90%; top: 60%; animation-delay: 1s;">🌸</span>
    <span class="float-icon" style="left: 50%; top: 85%; animation-delay: 3s;">💫</span>
  </div>
</section>

<style>
.hero {
  position: relative;
  height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  cursor: default;
}

.bg, .plants-container, .leaves-container, .content-container {
  position: absolute;
  inset: 0;
  pointer-events: none;
  transition: transform 0.1s ease-out;
}

.bg {
  z-index: 0;
}

.plants-container {
  z-index: 1;
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.leaves-container {
  z-index: 2;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.content-container {
  z-index: 3;
  display: flex;
  justify-content: center;
  align-items: center;
  pointer-events: auto;
}

.butterflies-container {
  position: absolute;
  inset: 0;
  z-index: 4;
  pointer-events: none;
}

.gradient {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg,#fce4ec,#f8bbd0,#c5e1a5,#aed581,#dcedc8);
  background-size: 400% 400%;
  animation: gradientFlow 15s ease infinite;
}

@keyframes gradientFlow {
  0%,100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.plant, .leaf {
  position: absolute;
  width: 500px;
  opacity: 0.8;
  filter: drop-shadow(2px 4px 6px rgba(0,0,0,0.1));
}

.plant.left { 
  left: -80px; 
  bottom: 5%; 
}

.plant.right { 
  right: -80px; 
  bottom: 5%; 
}

.leaf.left { 
  left: -100px; 
  top: 5%; 
}

.leaf.right { 
  right: -100px; 
  top: 5%; 
}

.content {
  position: relative;
  text-align: center;
  padding: 0;
}

.title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2.5rem, 8vw, 5rem);
  color: #4a5568;
  margin-bottom: 1rem;
  text-shadow: 2px 2px 4px rgba(255, 255, 255, 0.5);
}

.gradient-text {
  background: linear-gradient(135deg,#9c27b0,#4caf50);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.subtitle {
  font-size: 1.2rem;
  color: #5f6c5f;
  margin-bottom: 2rem;
}

.cta {
  padding: 1.2rem 3rem;
  border-radius: 50px;
  border: none;
  background: linear-gradient(135deg,#9c27b0,#7b1fa2);
  color: white;
  font-size: 1.1rem;
  cursor: pointer;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.cta:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}

.butterfly {
  position: absolute;
  font-size: 2rem;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.3));
  transition: left 0.05s linear, top 0.05s linear;
  animation: subtleFlap 0.4s ease-in-out infinite;
}

@keyframes subtleFlap {
  0%, 100% { 
    transform: translate(-50%, -50%) scale(1); 
  }
  50% { 
    transform: translate(-50%, -50%) scale(0.95, 1.05); 
  }
}

/* Section Scroll */
#sectionScroll { 
  min-height: 100vh;
  opacity: 0;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  transition: opacity 1.5s ease;
  padding: 4rem 2rem;
}

#sectionScroll.visible { 
  opacity: 1;
  animation: slideUpFade 1.2s ease-out;
}

@keyframes slideUpFade {
  from {
    opacity: 0;
    transform: translateY(50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.layer-bg { 
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #e8f5e9, #fff9c4, #f3e5f5, #e1f5fe);
  background-size: 400% 400%;
  animation: gradientShift 20s ease infinite;
  z-index: 0;
  transition: transform 0.3s ease-out;
}

@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.scroll-content {
  position: relative;
  z-index: 2;
  max-width: 1200px;
  width: 100%;
  transition: transform 0.3s ease-out;
}

.scroll-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2.5rem, 6vw, 4rem);
  color: #2d3748;
  text-align: center;
  margin-bottom: 3rem;
  text-shadow: 2px 2px 8px rgba(255, 255, 255, 0.8);
}

.zen-text {
  background: linear-gradient(135deg, #4caf50, #2196f3);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  margin-bottom: 4rem;
}

.feature-card {
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 2rem;
  text-align: center;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  transition: transform 0.5s ease, box-shadow 0.3s ease;
  border: 1px solid rgba(255, 255, 255, 0.8);
}

.feature-card:hover {
  box-shadow: 0 12px 48px rgba(0, 0, 0, 0.15);
}

.icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.feature-card h3 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.5rem;
  color: #4a5568;
  margin-bottom: 0.8rem;
}

.feature-card p {
  color: #718096;
  line-height: 1.6;
}

.image-gallery {
  display: flex;
  justify-content: center;
  gap: 3rem;
  flex-wrap: wrap;
  margin-top: 3rem;
}

.gallery-item {
  text-align: center;
  transition: transform 0.5s ease;
}

.placeholder-img {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 5rem;
  margin-bottom: 1rem;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(5px);
  transition: transform 0.3s ease;
}

.gallery-item:hover .placeholder-img {
  transform: scale(1.1) rotate(5deg);
}

.nature { 
  background: linear-gradient(135deg, #ffccbc, #ffab91);
}

.peace { 
  background: linear-gradient(135deg, #b2dfdb, #80cbc4);
}

.lotus { 
  background: linear-gradient(135deg, #ce93d8, #ba68c8);
}

.caption {
  font-style: italic;
  color: #5a6c7d;
  font-size: 1rem;
}

.particule { 
  position: absolute;
  width: 4px;
  height: 4px;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 50%;
  top: calc(var(--i) * 3%);
  left: calc(var(--i) * 3.3%);
  animation: float 15s linear infinite;
  animation-delay: calc(var(--i) * 0.2s);
  z-index: 1;
}

@keyframes float { 
  0% { transform: translate(0, 100vh); opacity: 0; }
  10%, 90% { opacity: 1; }
  100% { transform: translate(0, -100vh); opacity: 0; }
}

.floating-elements {
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;
}

.float-icon {
  position: absolute;
  font-size: 2.5rem;
  animation: floatAround 8s ease-in-out infinite;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.2));
}

@keyframes floatAround {
  0%, 100% { 
    transform: translate(0, 0) rotate(0deg);
  }
  25% { 
    transform: translate(20px, -20px) rotate(10deg);
  }
  50% { 
    transform: translate(0, -40px) rotate(-10deg);
  }
  75% { 
    transform: translate(-20px, -20px) rotate(5deg);
  }
}
</style>