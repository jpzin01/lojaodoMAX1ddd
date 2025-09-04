# Compre Aqui Seu Vap — Loja de Eletrônicos

Este repositório contém um site estático (HTML/CSS/JS) com **20 produtos eletrônicos** e imagens realistas geradas automaticamente.
O site utiliza pagamento via **PIX** (chave mostrada na página) e está pronto para ser publicado no **GitHub Pages**.

---

## O que está neste pacote

- `index.html` — página principal com catálogo, feedbacks e modal de pagamento via PIX.
- `style.css` — estilos (layout colorido).
- `script.js` — scripts que abrem o modal PIX.
- `img/` — imagens realistas dos 20 produtos + `logo.png`.
- `pix/qrcodepix.png` — QR Code gerado a partir da chave PIX informada.
- `README.md` — este arquivo com instruções de deploy.

---

## Como publicar no GitHub Pages — método **rápido** (via web)

1. Faça login em https://github.com e clique em **New repository**. Nome sugerido: `loja-eletronicos`.
2. Deixe como **Public** e clique em **Create repository**.
3. No repositório criado, clique em **Upload files** e arraste todo o conteúdo deste pacote (incluindo as pastas `img` e `pix`). Depois clique em **Commit changes**.
4. Vá em **Settings → Pages** (ou **Code and automation → Pages**), em **Source** selecione **Deploy from a branch** e escolha **main** + **/ (root)**. Salve.
5. Após alguns segundos/minutos o site ficará disponível em: `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO`.

---

## Como publicar no GitHub Pages — método com Git (linha de comando)

```bash
# dentro da pasta extraída do .zip
git init
git add .
git commit -m "Primeiro deploy da loja-eletronicos"
# crie um repositório no GitHub com o nome desejado (ex: loja-eletronicos)
# então adicione o remoto (substitua SEU-USUARIO e NOME-REPO)
git remote add origin https://github.com/SEU-USUARIO/NOME-REPO.git
git branch -M main
git push -u origin main
```

Depois, vá em **Settings → Pages** do repositório e ative o deploy pela branch `main` (root).

---

## Personalizações recomendadas

- Substituir a `pix/qrcodepix.png` por um QR Code oficial/dinâmico gerado pela sua conta/serviço de pagamentos. A imagem atual é baseada na chave informada, mas verifique na sua instituição financeira.
- Atualizar preços, descrições e informações de frete no `index.html` conforme necessário.
- Trocar as imagens por fotos reais dos seus produtos (se preferir).

---

## Suporte

Se quiser, eu posso:
- Subir os arquivos direto para um repositório GitHub (você me passa o nome do repo e seu usuário).  
- Gerar QR Code dinâmico/estático oficial (me passe a chave definitiva ou instruções do seu PSP).  
- Ajustar textos, preços ou o visual do site.

---
