# CT Alex Santos — Vôlei de Praia

Site institucional do **CT Alex Santos**, centro de treinamento de vôlei de praia na Praia de Manaíra, em João Pessoa – PB.

🌐 **No ar:** https://ctalexsantos.github.io

## Seções

- **Início:** chamada principal, botões para o WhatsApp e resumo de horários e preços
- **Sobre:** história do CT e formação do professor Alex Santos
- **Turmas:** níveis iniciante e intermediário (segundas e quartas, das 19h às 20h)
- **Planos:** mensal, trimestral e semestral
- **Galeria:** fotos dos treinos e torneios, que abrem ampliadas ao clicar
- **Localização:** mapa da Praia de Manaíra, em frente ao Arc Restaurante
- **Contato:** WhatsApp (83) 99379-2828 e Instagram [@ct_alexsantos](https://www.instagram.com/ct_alexsantos/)

## Estrutura

```
├── index.html   # conteúdo da página
├── style.css    # estilos (cores, fontes e layout responsivo)
└── img/         # logo, favicon e fotos otimizadas para web
```

O site é feito em HTML, CSS e um pouco de JavaScript puro, sem frameworks nem etapa de build. As fontes (Barlow e Barlow Condensed) vêm do Google Fonts.

## Como editar

| O que mudar | Onde |
|---|---|
| Textos, preços e horários | `index.html` |
| Número do WhatsApp | `index.html`: busque por `5583993792828` (links) e `99379-2828` (texto) |
| Cores | `style.css`, variáveis no início do arquivo (`:root`) |
| Fotos | Coloque o arquivo em `img/` e atualize o caminho em `index.html` |

Para as fotos, use JPG com no máximo **1600 px** de largura e de preferência menos de 400 KB, para o site carregar rápido no celular.

## Ver no computador

Abra o `index.html` no navegador ou, para simular o servidor:

```bash
python -m http.server 8000
# acesse http://localhost:8000
```

## Publicação

O site é hospedado no **GitHub Pages**. Todo push na branch `main` publica automaticamente em cerca de 1 minuto.
