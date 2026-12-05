# DentalClic — versão Demo (teste grátis de 3 dias)

Cópia do app piloto **sem a marca do Dr. Ygor**, para enviar a dentistas interessados.
**O app do Dr. Ygor não foi alterado** (repositório ygor-odonto só foi lido).

## Publicar (GitHub Pages)
1. Na organização **monolitos-digital**, crie o repositório público **dentalclic-demo**.
2. Envie os 7 arquivos desta pasta (Add file → Upload files) e clique em **Commit changes**.
3. Settings → Pages → Branch **main**, pasta **/ (root)** → Save.
4. Em 1 a 3 minutos: **https://monolitos-digital.github.io/dentalclic-demo/**
5. Depois: apontar **demo.dentalclic.com.br** para o repositório.

**Nunca envie este index.html para ygor-odonto.** Se acontecer, o app mostra uma faixa vermelha de alerta.

## Como funciona
- 1ª abertura: o dentista informa tratamento, nome, CRO (UF e nº), especialidade, WhatsApp, e-mail, cidade e Instagram (opcional). O teste de 3 dias começa nesse momento. Nome e CRO ficam fixos; a logo é um monograma com as iniciais (azul #0F2240 e dourado #C8A227).
- Opção (marcada) de começar com 3 pacientes de exemplo, 3 consultas e 1 orçamento, todos fictícios.
- **Versão única:** todas as funções liberadas (agenda, pacientes, orçamento ilustrado, anamnese, 5 termos, receita, recibo, cópia de segurança).
- Marca d'água "DEMONSTRAÇÃO · SEM VALIDADE" na tela e nos PDFs + rodapé "VERSÃO DE DEMONSTRAÇÃO — documento sem validade".
- Faixa no topo com o tempo restante (fica vermelha nas últimas 24 h, e "O que está incluído" abre sozinho uma vez).
- **Como usar** (10 assuntos) e **O que está incluído** (lista de funções, "ao contratar" e preço de lançamento).
- Fim do teste: tela travada com "Quero contratar" (WhatsApp comercial 85 99203-7085, mensagem já com nome, CRO, cidade e WhatsApp) e "Baixar meus dados" (cópia com senha, restaurável no app contratado em Ajustes → Restaurar cópia).
- Início do teste gravado em localStorage + IndexedDB + cookie; vale a data mais antiga; atrasar o relógio não estende. Apagar todos os dados do navegador reinicia o teste (trava definitiva só com a nuvem).

## Onde mudar
No topo do bloco "DEMO DENTALCLIC" do index.html:
- `TESTE_DIAS` — duração do teste
- `WA_COMERCIAL` — WhatsApp do botão "Quero contratar"
- `MOSTRAR_PRECOS` e `PRECO` — preços exibidos
- `INCLUIDO`, `AO_CONTRATAR`, `AJUDA` — textos das telas

## Atualizar
Envie o novo index.html e aumente a versão no sw.js (`dentalclic-demo-v1` → v2…).
Chaves: perfil `dentalclic_demo_perfil`, teste `dentalclic_demo_teste` (localStorage e IndexedDB), cookie `dcdemo`, dados `dentalclic-demo` (IndexedDB).
