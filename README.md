<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Roma Shop — Atendimento e Curadoria</title>
  <style>
    :root {
      --bg: #f4f7fb;
      --card: #ffffff;
      --primary: #1d4ed8;
      --primary-dark: #1e3a8a;
      --accent: #0f172a;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --wa-bg: #efeae2;
      --wa-in: #ffffff;
      --wa-out: #d9fdd3;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: linear-gradient(180deg, #eff6ff 0%, var(--bg) 55%, #e2e8f0 100%);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      padding: 20px 14px 40px;
    }

    .app-shell {
      width: 100%;
      max-width: 420px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    @keyframes dropFade {
      0% {
        opacity: 0;
        transform: translateY(-16px);
      }
      100% {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .anim-drop {
      opacity: 0;
      animation: dropFade 0.65s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .delay-1 { animation-delay: 0.08s; }
    .delay-2 { animation-delay: 0.18s; }
    .delay-3 { animation-delay: 0.28s; }

    .hero-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 24px 20px;
      text-align: center;
      box-shadow: 0 12px 30px rgba(15, 23, 42, 0.06);
    }

    .logo-ring {
      width: 84px;
      height: 84px;
      margin: 0 auto 12px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--primary), #3b82f6);
      padding: 3px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 8px 20px rgba(29, 78, 216, 0.22);
    }

    .logo-inner {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      background: var(--card);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 1.15rem;
      color: var(--primary-dark);
      letter-spacing: -0.02em;
    }

    .brand-title {
      font-size: 1.55rem;
      font-weight: 800;
      color: var(--accent);
      letter-spacing: -0.02em;
    }

    .brand-tag {
      display: inline-block;
      margin-top: 6px;
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--primary);
      background: #eff6ff;
      padding: 5px 12px;
      border-radius: 999px;
    }

    .hero-photo {
      width: 100%;
      height: 175px;
      object-fit: cover;
      border-radius: 16px;
      margin: 16px 0 14px;
      border: 1px solid var(--border);
    }

    .brand-copy {
      font-size: 0.94rem;
      line-height: 1.5;
      color: var(--muted);
      margin-bottom: 18px;
    }

    .btn-primary {
      width: 100%;
      border: none;
      border-radius: 14px;
      padding: 15px 18px;
      font-size: 1rem;
      font-weight: 700;
      color: #ffffff;
      background: var(--primary);
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      transition: transform 0.15s ease, background 0.2s ease;
      box-shadow: 0 8px 18px rgba(29, 78, 216, 0.25);
    }

    .btn-primary:hover {
      background: var(--primary-dark);
    }

    .btn-primary:active {
      transform: scale(0.98);
    }

    .spinner {
      width: 18px;
      height: 18px;
      border: 2.5px solid rgba(255, 255, 255, 0.35);
      border-top-color: #ffffff;
      border-radius: 50%;
      animation: spin 0.75s linear infinite;
      display: none;
    }

    .loading .spinner {
      display: inline-block;
    }

    @keyframes spin {
      to { transform: rotate(360deg); }
    }

    .flow-panel {
      display: none;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 24px;
      overflow: hidden;
      box-shadow: 0 14px 32px rgba(15, 23, 42, 0.08);
      animation: dropFade 0.4s ease forwards;
    }

    .flow-panel.active {
      display: block;
    }

    .wa-header {
      background: #075e54;
      color: #ffffff;
      padding: 12px 16px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .wa-avatar {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: #ffffff;
      color: var(--primary-dark);
      font-weight: 800;
      font-size: 0.85rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .wa-title {
      font-weight: 700;
      font-size: 0.96rem;
    }

    .wa-status {
      font-size: 0.75rem;
      color: #dcfce7;
    }

    .wa-body {
      background-color: var(--wa-bg);
      padding: 16px 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .bubble-in {
      background: var(--wa-in);
      padding: 11px 13px;
      border-radius: 4px 14px 14px 14px;
      font-size: 0.9rem;
      line-height: 1.45;
      max-width: 90%;
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.06);
    }

    .bubble-out {
      align-self: flex-end;
      background: var(--wa-out);
      padding: 9px 13px;
      border-radius: 14px 4px 14px 14px;
      font-size: 0.88rem;
      font-weight: 600;
      color: #052e16;
      max-width: 85%;
    }

    .options-grid {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-top: 4px;
    }

    .opt-btn {
      width: 100%;
      text-align: left;
      background: #ffffff;
      border: 1px solid #cbd5e1;
      border-radius: 12px;
      padding: 11px 13px;
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--accent);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .opt-btn:hover {
      border-color: var(--primary);
      background: #eff6ff;
    }

    .wa-cta {
      display: block;
      text-align: center;
      text-decoration: none;
      margin-top: 8px;
      background: #16a34a;
      color: #ffffff;
      font-weight: 700;
      font-size: 0.92rem;
      padding: 13px 16px;
      border-radius: 12px;
      box-shadow: 0 6px 14px rgba(22, 163, 74, 0.25);
    }

    .footer-note {
      text-align: center;
      font-size: 0.76rem;
      color: var(--muted);
      padding: 4px 8px;
    }
  </style>
</head>
<body>
  <main class="app-shell">
    <section class="hero-card anim-drop delay-1">
      <div class="logo-ring">
        <div class="logo-inner">ROMA</div>
      </div>
      <h1 class="brand-title anim-drop delay-2">Roma Shop</h1>
      <span class="brand-tag anim-drop delay-2">Curadoria • Preço Justo • Atendimento Rápido</span>

      <img
        class="hero-photo anim-drop delay-3"
        src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?auto=format&fit=crop&w=900&q=80"
        alt="Seleção de produtos e experiência de compra na Roma Shop"
      />

      <p class="brand-copy anim-drop delay-3">
        Encontre novidades úteis para o seu dia a dia com compra descomplicada, envio rápido e suporte direto com quem entende do seu pedido.
      </p>

      <button id="startBtn" class="btn-primary anim-drop delay-3" type="button" onclick="iniciarFluxo()">
        <span class="spinner" id="btnSpinner"></span>
        <span id="btnLabel">Iniciar atendimento</span>
      </button>
    </section>

    <section id="waFlow" class="flow-panel" aria-live="polite">
      <div class="wa-header">
        <div class="wa-avatar">RS</div>
        <div>
          <div class="wa-title">Roma Shop • Pré-Atendimento</div>
          <div class="wa-status">Online agora • Resposta rápida</div>
        </div>
      </div>

      <div class="wa-body" id="waMessages">
        <div class="bubble-in">
          Olá! Bem-vindo à <strong>Roma Shop</strong> 👋<br />
          Como posso te ajudar hoje? Escolha uma opção abaixo:
        </div>

        <div class="options-grid" id="menuOptions">
          <button class="opt-btn" type="button" onclick="escolherOpcao('Ver catálogo e destaques', 'Separei os itens mais procurados da Roma Shop para você conferir. Quer ver as novidades ou já pedir um item específico?')">
            1️⃣ Ver catálogo e destaques
          </button>
          <button class="opt-btn" type="button" onclick="escolherOpcao('Frete, prazos e pagamento', 'Trabalhamos com envio rápido, condições facilitadas e acompanhamento do pedido até a entrega. Quer simular frete para o seu CEP?')">
            2️⃣ Frete, prazos e pagamento
          </button>
          <button class="opt-btn" type="button" onclick="escolherOpcao('Falar com atendimento', 'Perfeito! Vou te encaminhar agora para o atendimento direto da Roma Shop com sua mensagem pronta.')">
            3️⃣ Falar com atendimento
          </button>
          <button class="opt-btn" type="button" onclick="escolherOpcao('Retirada / Localização', 'Você pode consultar a localização ou combinar detalhes de retirada/entrega diretamente no WhatsApp.')">
            4️⃣ Retirada / Localização
          </button>
        </div>
      </div>
    </section>

    <p class="footer-note">Roma Shop — Atendimento ágil e transparente.</p>
  </main>

  <script>
    const WHATSAPP_NUMBER = "5547999999999"; // Substitua pelo número da Roma Shop com DDI + DDD

    function iniciarFluxo() {
      const btn = document.getElementById("startBtn");
      const label = document.getElementById("btnLabel");
      const flow = document.getElementById("waFlow");

      if (btn.classList.contains("loading")) return;

      btn.classList.add("loading");
      label.textContent = "Conectando...";

      setTimeout(() => {
        btn.classList.remove("loading");
        label.textContent = "Atendimento iniciado";
        flow.classList.add("active");
        flow.scrollIntoView({ behavior: "smooth", block: "start" });
      }, 650);
    }

    function escolherOpcao(escolha, respostaBot) {
      const waBody = document.getElementById("waMessages");
      const menu = document.getElementById("menuOptions");
      if (menu) menu.remove();

      const outBubble = document.createElement("div");
      outBubble.className = "bubble-out";
      outBubble.textContent = escolha;

      const inBubble = document.createElement("div");
      inBubble.className = "bubble-in";
      inBubble.textContent = respostaBot;

      const textoWa = encodeURIComponent(
        `Olá Roma Shop! Vim pela página inicial e escolhi a opção: *${escolha}*.`
      );

      const ctaLink = document.createElement("a");
      ctaLink.className = "wa-cta";
      ctaLink.href = `https://wa.me/${WHATSAPP_NUMBER}?text=${textoWa}`;
      ctaLink.target = "_blank";
      ctaLink.rel = "noopener noreferrer";
      ctaLink.textContent = "Continuar no WhatsApp da Roma Shop";

      waBody.appendChild(outBubble);
      waBody.appendChild(inBubble);
      waBody.appendChild(ctaLink);
    }
  </script>
</body>
</html>
