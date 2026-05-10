# ryanfortes304.github.io
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kepos — Reserve sua Pipoca</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,400&family=Lato:wght@300;400&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --creme:     #F8F0E3;
  --creme2:    #EFE3CC;
  --marrom:    #5C3317;
  --marrom2:   #3D2008;
  --marrom-cl: #8B5E3C;
  --laranja:   #C4733A;
  --laranja-cl:#E09A68;
  --pastel-r:  #E8C9B0;
  --pastel-v:  #C5B99A;
  --verde:     #6B7C4A;
  --ouro:      #C9963A;
  --texto:     #2E1B0E;
}
html { scroll-behavior: smooth; }
body { background: var(--creme); color: var(--texto); font-family: 'Lato', sans-serif; font-weight: 300; overflow-x: hidden; }

/* HERO */
.hero { min-height: 100vh; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 60px 24px 80px; position: relative; background: radial-gradient(ellipse at 50% 20%, #FFF8EE 0%, var(--creme) 65%); text-align: center; overflow: hidden; }
.hero-badge { font-family: 'Cormorant Garamond', serif; font-size: 0.72rem; letter-spacing: 5px; text-transform: uppercase; color: var(--ouro); margin-bottom: 20px; animation: fadeUp 0.8s ease both; }
.hero h1 { font-family: 'Playfair Display', serif; font-size: clamp(3.2rem, 12vw, 7rem); font-weight: 700; color: var(--marrom2); line-height: 0.95; animation: fadeUp 0.8s ease both 0.15s; }
.hero h1 em { font-style: italic; color: var(--laranja); }
.hero-divider { width: 60px; height: 1.5px; background: linear-gradient(90deg, transparent, var(--ouro), transparent); margin: 24px auto; animation: fadeUp 0.8s ease both 0.3s; }
.hero-sub { font-family: 'Cormorant Garamond', serif; font-size: clamp(1rem, 3vw, 1.4rem); color: var(--marrom-cl); max-width: 480px; line-height: 1.7; animation: fadeUp 0.8s ease both 0.4s; }
.hero-verse { margin-top: 28px; font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 0.95rem; color: var(--pastel-v); animation: fadeUp 0.8s ease both 0.55s; }
.btn-hero { display: inline-block; margin-top: 36px; padding: 16px 44px; background: var(--marrom); color: var(--creme); font-family: 'Cormorant Garamond', serif; font-size: 1.1rem; letter-spacing: 2px; text-decoration: none; border-radius: 50px; border: none; cursor: pointer; transition: background 0.3s ease; animation: fadeUp 0.8s ease both 0.65s; }
.btn-hero:hover { background: var(--laranja); }

/* SEÇÕES */
.section-label { font-size: 0.68rem; letter-spacing: 5px; text-transform: uppercase; color: var(--ouro); margin-bottom: 14px; }
.sec { padding: 80px 24px; position: relative; z-index: 1; }
.sec-inner { max-width: 720px; margin: 0 auto; }
.sec-title { font-family: 'Playfair Display', serif; font-size: clamp(1.8rem, 5vw, 2.6rem); color: var(--marrom2); margin-bottom: 24px; line-height: 1.2; }
.sec-title em { font-style: italic; color: var(--laranja); }

/* HISTÓRIA */
.historia p { font-family: 'Cormorant Garamond', serif; font-size: 1.1rem; color: var(--marrom-cl); line-height: 1.9; margin-bottom: 14px; }
.historia p strong { color: var(--laranja); font-weight: 600; }
.historia-bloco { padding-top: 28px; border-top: 1px solid var(--creme2); margin-top: 28px; }
.historia-bloco h3 { font-family: 'Playfair Display', serif; font-size: 1.3rem; color: var(--marrom2); margin-bottom: 12px; }
.historia-bloco h3 em { font-style: italic; color: var(--laranja); }
.visao-item { display: flex; align-items: center; gap: 12px; font-family: 'Cormorant Garamond', serif; font-size: 1.05rem; color: var(--marrom-cl); padding: 6px 0; }

/* SABORES */
.sabores-section { padding: 80px 24px; background: linear-gradient(180deg, transparent, rgba(196,115,58,0.05), transparent); }
.sabores-section h2 { font-family: 'Playfair Display', serif; font-size: clamp(1.8rem, 5vw, 2.4rem); color: var(--marrom2); text-align: center; margin-bottom: 8px; }
.sabores-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 16px; max-width: 900px; margin: 40px auto 0; }
.sabor-card { background: white; border-radius: 20px; padding: 28px 20px; text-align: center; cursor: pointer; border: 2px solid transparent; transition: all 0.3s ease; box-shadow: 0 2px 16px rgba(92,51,23,0.07); position: relative; overflow: hidden; }
.sabor-card::before { content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 3px; background: linear-gradient(90deg, var(--laranja), var(--ouro)); transform: scaleX(0); transition: transform 0.3s ease; }
.sabor-card:hover::before, .sabor-card.selected::before { transform: scaleX(1); }
.sabor-card:hover { border-color: var(--laranja-cl); transform: translateY(-4px); box-shadow: 0 12px 32px rgba(196,115,58,0.15); }
.sabor-card.selected { border-color: var(--laranja); background: linear-gradient(135deg, #FFF8F2, white); }
.sabor-card.esgotado { opacity: 0.5; cursor: not-allowed; }
.sabor-emoji { font-size: 2.2rem; margin-bottom: 10px; display: block; }
.sabor-nome { font-family: 'Cormorant Garamond', serif; font-size: 1.05rem; font-weight: 600; color: var(--marrom2); margin-bottom: 6px; }
.sabor-preco { font-family: 'Cormorant Garamond', serif; font-size: 1rem; color: var(--laranja); }
.sabor-tag { position: absolute; top: 12px; right: 12px; background: var(--laranja); color: white; font-size: 0.6rem; padding: 3px 8px; border-radius: 20px; letter-spacing: 1px; text-transform: uppercase; }
.qty-control { display: none; align-items: center; justify-content: center; gap: 12px; margin-top: 14px; }
.sabor-card.selected .qty-control { display: flex; }
.qty-btn { width: 28px; height: 28px; border-radius: 50%; border: 1.5px solid var(--laranja); background: transparent; color: var(--laranja); font-size: 1.1rem; cursor: pointer; transition: all 0.2s; display: flex; align-items: center; justify-content: center; }
.qty-btn:hover { background: var(--laranja); color: white; }
.qty-num { font-family: 'Cormorant Garamond', serif; font-size: 1.2rem; color: var(--marrom2); min-width: 24px; text-align: center; }

/* FORMULÁRIO */
.form-section { padding: 60px 24px 100px; max-width: 600px; margin: 0 auto; }
.form-section h2 { font-family: 'Playfair Display', serif; font-size: clamp(1.8rem, 5vw, 2.4rem); color: var(--marrom2); text-align: center; margin-bottom: 8px; }
.form-card { background: white; border-radius: 24px; padding: 40px 36px; box-shadow: 0 4px 40px rgba(92,51,23,0.1); margin-top: 36px; }
.form-group { margin-bottom: 22px; }
.form-group label { display: block; font-family: 'Cormorant Garamond', serif; font-size: 0.85rem; letter-spacing: 2px; text-transform: uppercase; color: var(--marrom-cl); margin-bottom: 8px; }
.form-group input, .form-group textarea { width: 100%; padding: 14px 18px; border: 1.5px solid var(--creme2); border-radius: 12px; font-family: 'Cormorant Garamond', serif; font-size: 1rem; color: var(--texto); background: var(--creme); outline: none; transition: border-color 0.3s; -webkit-appearance: none; }
.form-group input:focus, .form-group textarea:focus { border-color: var(--laranja); }
.form-group textarea { resize: vertical; min-height: 80px; }
.pagamento-options, .bairro-options { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.pag-opt, .bairro-opt { border: 1.5px solid var(--creme2); border-radius: 12px; padding: 12px; text-align: center; cursor: pointer; transition: all 0.2s; font-family: 'Cormorant Garamond', serif; font-size: 0.95rem; color: var(--marrom-cl); background: var(--creme); }
.pag-opt:hover, .bairro-opt:hover { border-color: var(--laranja-cl); }
.pag-opt.selected, .bairro-opt.selected { border-color: var(--laranja); background: #FFF5EE; color: var(--laranja); }
.resumo-box { background: linear-gradient(135deg, var(--creme), #FFF5EE); border-radius: 16px; padding: 20px 22px; margin: 24px 0; border: 1px solid var(--pastel-r); }
.resumo-title { font-family: 'Cormorant Garamond', serif; font-size: 0.75rem; letter-spacing: 3px; text-transform: uppercase; color: var(--ouro); margin-bottom: 12px; }
.resumo-item { display: flex; justify-content: space-between; font-family: 'Cormorant Garamond', serif; font-size: 1rem; color: var(--marrom-cl); padding: 4px 0; }
.resumo-total { display: flex; justify-content: space-between; font-family: 'Playfair Display', serif; font-size: 1.2rem; color: var(--marrom2); border-top: 1px solid var(--pastel-r); margin-top: 10px; padding-top: 10px; }
.btn-submit { width: 100%; padding: 18px; background: var(--marrom); color: var(--creme); font-family: 'Cormorant Garamond', serif; font-size: 1.15rem; letter-spacing: 2px; border: none; border-radius: 14px; cursor: pointer; transition: background 0.3s; }
.btn-submit:hover { background: var(--laranja); }

/* MOVIMENTO - CARDS */
.mov-card { display: flex; gap: 24px; align-items: flex-start; margin-bottom: 20px; background: white; border-radius: 20px; padding: 28px; box-shadow: 0 2px 20px rgba(92,51,23,0.07); }
.mov-card-dark { display: flex; gap: 24px; align-items: flex-start; background: linear-gradient(135deg, #2E1B0E, #5C3317); border-radius: 20px; padding: 28px; box-shadow: 0 4px 28px rgba(61,32,8,0.2); }
.mov-icon { font-size: 2.2rem; flex-shrink: 0; margin-top: 4px; }
.mov-titulo { font-family: 'Playfair Display', serif; font-size: 1.15rem; color: var(--marrom2); margin-bottom: 8px; }
.mov-titulo-ouro { font-family: 'Playfair Display', serif; font-size: 1.15rem; color: var(--ouro); margin-bottom: 8px; }
.mov-texto { font-family: 'Cormorant Garamond', serif; font-size: 1.05rem; color: var(--marrom-cl); line-height: 1.85; }
.mov-texto-claro { font-family: 'Cormorant Garamond', serif; font-size: 1.05rem; color: #EFE3CC; line-height: 1.85; margin-bottom: 12px; }
.mov-versiculo { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 0.95rem; color: var(--ouro); }

/* INSTAGRAM */
.ig-card { max-width: 560px; margin: 0 auto; background: white; border-radius: 28px; padding: 44px 36px; box-shadow: 0 4px 36px rgba(92,51,23,0.1); text-align: center; }
.ig-card h2 { font-family: 'Playfair Display', serif; font-size: clamp(1.6rem, 4vw, 2.2rem); color: var(--marrom2); margin-bottom: 14px; line-height: 1.2; }
.ig-card h2 em { font-style: italic; color: var(--laranja); }
.ig-card p { font-family: 'Cormorant Garamond', serif; font-size: 1.05rem; color: var(--marrom-cl); line-height: 1.8; margin-bottom: 28px; }
.btn-ig { display: inline-block; padding: 16px 40px; background: var(--marrom); color: var(--creme); border-radius: 50px; font-family: 'Cormorant Garamond', serif; font-size: 1.05rem; letter-spacing: 1.5px; text-decoration: none; transition: background 0.3s; box-shadow: 0 4px 20px rgba(92,51,23,0.2); margin-bottom: 12px; }
.btn-ig:hover { background: var(--laranja); }

/* SUCESSO */
.sucesso-overlay { display: none; position: fixed; inset: 0; background: rgba(61,32,8,0.7); z-index: 100; align-items: center; justify-content: center; padding: 24px; }
.sucesso-overlay.show { display: flex; }
.sucesso-card { background: var(--creme); border-radius: 28px; padding: 50px 40px; text-align: center; max-width: 440px; width: 100%; animation: popIn 0.4s cubic-bezier(0.34,1.56,0.64,1); }
.sucesso-icon { font-size: 3.5rem; margin-bottom: 16px; }
.sucesso-card h3 { font-family: 'Playfair Display', serif; font-size: 1.8rem; color: var(--marrom2); margin-bottom: 12px; }
.sucesso-card p { font-family: 'Cormorant Garamond', serif; font-size: 1.1rem; color: var(--marrom-cl); line-height: 1.7; margin-bottom: 8px; }
.sucesso-card .verse { font-style: italic; color: var(--pastel-v); font-size: 0.95rem; margin-top: 16px; }
.btn-fechar { margin-top: 24px; padding: 14px 36px; background: var(--marrom); color: var(--creme); border: none; border-radius: 50px; font-family: 'Cormorant Garamond', serif; font-size: 1rem; cursor: pointer; transition: background 0.3s; }
.btn-fechar:hover { background: var(--laranja); }

/* FOOTER */
footer { text-align: center; padding: 40px 24px; border-top: 1px solid var(--creme2); }
footer .ft-brand { font-family: 'Playfair Display', serif; font-size: 1.6rem; color: var(--marrom2); display: block; margin-bottom: 6px; }
footer .ft-slogan { font-family: 'Cormorant Garamond', serif; font-style: italic; color: var(--marrom-cl); font-size: 0.95rem; }
footer .ft-ig { display: inline-block; margin-top: 14px; color: var(--laranja); font-size: 0.85rem; text-decoration: none; letter-spacing: 1px; }

@keyframes fadeUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
@keyframes popIn { from { opacity: 0; transform: scale(0.85); } to { opacity: 1; transform: scale(1); } }

@media (max-width: 480px) {
  .form-card { padding: 28px 20px; }
  .sabores-grid { grid-template-columns: 1fr 1fr; }
  .mov-card, .mov-card-dark { flex-direction: column; gap: 12px; }
}
</style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <div class="hero-badge">✦ Movimento Kepos ✦</div>
  <h1>Reserve sua<br><em>Pipoca</em></h1>
  <div class="hero-divider"></div>
  <p class="hero-sub">Feita com amor, entregue com propósito.<br>Cada pipoca carrega uma semente de esperança.</p>
  <p class="hero-verse">"Será como árvore plantada junto a correntes de águas" — Salmo 1:3</p>
  <a href="#reservar" class="btn-hero">Fazer minha reserva 🍿</a>
</section>

<!-- HISTÓRIA -->
<section class="sec" style="text-align:center">
  <div class="sec-inner historia">
    <div class="section-label">✦ Nossa história</div>
    <h2 class="sec-title">Do Enraizados<br>ao <em>Kepos</em></h2>
    <p>O Movimento Kepos nasceu do projeto <strong>"Enraizados"</strong>, um trabalho dedicado ao desenvolvimento espiritual de jovens da nossa igreja. Durante esse período, desenvolvemos iniciativas transformadoras que moldaram vidas e fortaleceram a fé.</p>
    <p>Dentro do Enraizados, trabalhávamos com <strong>EBA</strong> (Estudo Bíblico Ativo), <strong>IDE</strong> (Projeto de Evangelismo), <strong>Momento com Deus</strong> (cultos nas casas) e <strong>Quarto Secreto</strong> (momentos de oração com jovens).</p>

    <div class="historia-bloco">
      <h3>Jardim em <em>Grego</em></h3>
      <p>Assim como um jardim bem cultivado produz frutos abundantes, nosso movimento busca <strong>enraizar as pessoas em Cristo</strong>, formando uma comunidade forte, unida e frutífera.</p>
      <p>Cada pessoa é como uma árvore plantada no jardim de Deus, desenvolvendo raízes profundas que a sustentam e a fazem crescer em fé e propósito.</p>
    </div>

    <div class="historia-bloco">
      <h3>Em constante <em>Evolução</em></h3>
      <p>Em breve, expandiremos nossas atividades para incluir:</p>
      <div style="text-align:left;margin-top:16px">
        <div class="visao-item">🎁 <span>Personalizados e produtos customizados</span></div>
        <div class="visao-item">🖨️ <span>Impressão 3D de peças exclusivas</span></div>
        <div class="visao-item">✨ <span>Acessórios únicos e significativos</span></div>
      </div>
    </div>

    <div class="historia-bloco">
      <p>Nossas pipocas artesanais são feitas com amor e dedicação. Os valores arrecadados <strong>ajudam a fortalecer o movimento</strong> e contribuem para o casamento dos fundadores. 🍿</p>
    </div>
  </div>
</section>

<!-- SABORES -->
<section class="sabores-section" id="reservar">
  <div class="section-label" style="text-align:center">✦ Escolha seu sabor</div>
  <h2>Nossos Sabores</h2>
  <p style="text-align:center;font-family:'Cormorant Garamond',serif;font-size:1.05rem;color:var(--marrom-cl);margin-top:8px">Clique para selecionar e escolher a quantidade</p>
  <div class="sabores-grid" id="saboresGrid"></div>
</section>

<!-- FORMULÁRIO -->
<section class="form-section">
  <div class="section-label" style="text-align:center">✦ Dados da reserva</div>
  <h2>Complete sua Reserva</h2>
  <div class="form-card">
    <div class="resumo-box" id="resumoBox" style="display:none">
      <div class="resumo-title">✦ Seu pedido</div>
      <div id="resumoItens"></div>
      <div class="resumo-total"><span>Total</span><span id="resumoTotal">R$ 0,00</span></div>
    </div>
    <div class="form-group">
      <label>Seu nome</label>
      <input type="text" id="nome" placeholder="Como podemos te chamar?" />
    </div>
    <div class="form-group">
      <label>WhatsApp</label>
      <input type="tel" id="whatsapp" placeholder="(13) 9 0000-0000" />
    </div>
    <div class="form-group">
      <label>Bairro de entrega</label>
      <div class="bairro-options">
        <div class="bairro-opt" data-bairro="Barra do Ribeira" onclick="selectBairro(this)">📍 Barra do Ribeira</div>
        <div class="bairro-opt" data-bairro="Iguape" onclick="selectBairro(this)">📍 Iguape</div>
      </div>
    </div>
    <div class="form-group">
      <label>Forma de pagamento</label>
      <div class="pagamento-options">
        <div class="pag-opt" data-pag="Pix" onclick="selectPag(this)">💚 Pix</div>
        <div class="pag-opt" data-pag="Débito" onclick="selectPag(this)">💳 Débito</div>
        <div class="pag-opt" data-pag="Crédito" onclick="selectPag(this)">💳 Crédito</div>
        <div class="pag-opt" data-pag="Dinheiro" onclick="selectPag(this)">💵 Dinheiro</div>
      </div>
    </div>
    <div class="form-group">
      <label>Observações (opcional)</label>
      <textarea id="obs" placeholder="Algum detalhe especial? Versículo favorito para incluir na embalagem?"></textarea>
    </div>
    <button class="btn-submit" onclick="enviarReserva()">🌱 Confirmar Reserva</button>
  </div>
</section>

<!-- MOVIMENTO -->
<section class="sec">
  <div class="sec-inner">
    <div style="text-align:center;margin-bottom:48px">
      <div class="section-label">✦ Mais que um produto</div>
      <h2 class="sec-title">Cada pipoca carrega<br><em>uma história</em></h2>
    </div>

    <div class="mov-card">
      <div class="mov-icon">🌱</div>
      <div>
        <div class="mov-titulo">Nascemos servindo</div>
        <p class="mov-texto">Antes de vender a primeira pipoca, já vendíamos pipocas — para levar jovens a um retiro. Não era negócio. Era oferta. O Kepos não começou numa loja. Começou num coração que descobriu que servir é a forma mais bonita de viver.</p>
      </div>
    </div>

    <div class="mov-card">
      <div class="mov-icon">🌳</div>
      <div>
        <div class="mov-titulo">Raízes que não saem</div>
        <p class="mov-texto">O Enraizados terminou. A liderança passou. Mas o que foi plantado naqueles jovens — e em nós — ficou. O Kepos é essa continuação. Dois noivos que não conseguem separar quem são do que fazem, porque propósito não tem horário de encerramento.</p>
      </div>
    </div>

    <div class="mov-card">
      <div class="mov-icon">💍</div>
      <div>
        <div class="mov-titulo">Um sonho em construção</div>
        <p class="mov-texto">Estamos construindo o casamento, a casa e o movimento ao mesmo tempo. Cada pipoca que você reserva é uma pedra nessa fundação. Você não está só comprando um lanche — está participando de algo que ainda está nascendo, e que um dia vai tocar muitas vidas.</p>
      </div>
    </div>

    <div class="mov-card-dark">
      <div class="mov-icon">✝</div>
      <div>
        <div class="mov-titulo-ouro">O que realmente nos move</div>
        <p class="mov-texto-claro">Não somos perfeitos. Somos dois que amam a Deus, que erraram, aprenderam, e escolheram continuar plantados. O objetivo do Kepos nunca foi vender — foi transformar, curar, libertar. Os produtos existem para sustentar o movimento. O movimento existe para servir pessoas. E tudo isso existe porque acreditamos que Deus planta propósito antes de plantar produto.</p>
        <p class="mov-versiculo">"Será como árvore plantada junto a correntes de águas." — Salmo 1:3</p>
      </div>
    </div>
  </div>
</section>

<!-- INSTAGRAM -->
<section class="sec" style="padding-top:0">
  
