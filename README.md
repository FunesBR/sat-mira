# SatMira — Mira Celeste de Satélites e Trens Starlink

Aplicação web móvel (PWA) que transforma o celular em uma **mira celeste em tempo real** usando **Acelerômetro**, **Giroscópio**, **Bússola (Magnetômetro)**, **GPS** e **Câmera AR** para localizar a olho nu a **Estação Espacial Internacional (ISS)**, **Estação Espacial Chinesa (Tiangong / CSS)**, **Trens da Starlink** e os satélites mais brilhantes passando acima da sua cabeça.

## Recursos Principais

- **Propagador Orbital SGP4 Real (zero dependências)**: Calcula posição 3D (ECI → ECEF → Azimute/Elevação topocêntrica) direto no navegador usando elementos TLE oficiais.
- **Física de Visibilidade a Olho Nu**: Só marca passagens quando as 3 condições reais acontecem ao mesmo tempo:
  1. Satélite acima do horizonte (elevação ≥ 14° no pico).
  2. Observador em crepúsculo ou noite (Sol abaixo de −4°).
  3. Satélite iluminado pelo Sol (fora da sombra/umbra da Terra) e com magnitude aparente visível (`mag ≤ +4.5`).
- **Mira com Orientação 3D sem Travamento no Zênite**: Usa matriz de rotação completa `Rz(α) · Rx(β) · Ry(γ)` para apontar para o alto (inclusive 90° sobre a cabeça) sem *gimbal lock*, com suavização vetorial e rotação natural do horizonte.
- **Setas de Orientação + Alerta de Travamento**: Indica exatamente para onde girar e inclinar o celular (*"Gire 35° p/ DIREITA • Incline 22° p/ CIMA"*), com vibração e bipe ao travar o alvo na mira.
- **Onde Vai Aparecer (AOS → MÁX → Ocaso/Sombra)**: Desenha o arco completo da trajetória no céu e um marcador pulsante **APARECE AQUI** para você posicionar o celular antes do satélite surgir.
- **Calibração Celeste Real**: Mostra a **Lua**, o **Cruzeiro do Sul**, **Órion** e as 40 estrelas mais brilhantes na posição exata do seu GPS, além de estimar a declinação magnética (~−22° no Brasil) e permitir ajuste fino.
- **Sincronização CelesTrak + Detector de Trens Starlink**: Baixa órbitas atualizadas do CelesTrak (com cache local de 2h) e detecta automaticamente lançamentos recentes da Starlink em formação fechada.
- **Modo Visão Noturna (Vermelho)**: Preserva a adaptação dos olhos ao escuro durante a observação ao ar livre.

## Como Usar no Celular

Os navegadores móveis (Android Chrome e iOS Safari) **exigem HTTPS** para liberar GPS, Acelerômetro, Bússola e Câmera AR:

1. Publique esta pasta (`index.html`, `manifest.json`, `sw.js`) em qualquer hospedagem HTTPS estática (Vercel, GitHub Pages, Firebase Hosting ou Cloud Run).
2. Abra o link no navegador do celular e toque em **"Adicionar à Tela Inicial"** para instalar como app (funciona inclusive offline no campo).
3. Toque em **Sensores** (no iOS, aceite o pedido de Movimento e Orientação) e em **Usar meu GPS real**.
4. Aponte o celular para o céu seguindo a seta âmbar até travar o alvo na mira!
