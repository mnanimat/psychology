# Sites Interativos MN Animat

Pacote com 3 sites estáticos prontos para GitHub e Vercel, sem dependências de npm:

1. `psicologia/` — landing page interativa para serviço de psicologia.
2. `imoveis/` — landing page interativa para corretora/imobiliária.
3. `proposta-local/` — site/proposta comercial para vender criação de site a negócios locais.

## Como publicar na Vercel

1. Envie todos os arquivos para um repositório no GitHub.
2. Na Vercel, clique em **Add New Project**.
3. Importe o repositório.
4. Framework: **Other** ou **Static**.
5. Build Command: deixe vazio.
6. Output Directory: deixe vazio ou `/`.
7. Deploy.

## Como testar no computador

Basta abrir `index.html` no navegador.

Ou rode um servidor local:

```bash
python -m http.server 3000
```

Depois acesse:

- http://localhost:3000/
- http://localhost:3000/psicologia/
- http://localhost:3000/imoveis/
- http://localhost:3000/proposta-local/

## Observações importantes

- As imagens são ilustrações SVG autorais geradas no próprio projeto, em formato vetorial.
- Troque textos, telefone, Instagram, e-mail e WhatsApp antes de publicar.
- O site de psicologia evita promessas de cura/resultado e possui aviso de emergência.
- Os formulários são visuais. Para receber mensagens reais, conecte Formspree, Basin, Supabase, Firebase ou backend próprio.
