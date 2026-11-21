# RobÃ´ de IA para crianÃ§a: o que vocÃª precisa saber antes de comprar

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![RobÃ´ de IA para crianÃ§a](guia/assets/banner.jpg)](https://inematds.github.io/robo-ia-crianca/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

Este guia explica os robÃ´s de IA baratos para crianÃ§a que aparecem nos marketplaces brasileiros. Eles nÃ£o tÃªm inteligÃªncia dentro: gravam a voz (e, em alguns modelos, a imagem) e mandam pela internet para serviÃ§os de IA na China, que respondem em voz. Aqui vocÃª vÃª os riscos, um checklist para usar antes de comprar, os cuidados se jÃ¡ comprou, um **kit do educador** (aula de 30 min com cartaz, atividade e bilhete), um **vigia de rede** que mostra com quem o robÃ´ conversa e um caminho, ainda a testar, para que o "cÃ©rebro" rode no seu prÃ³prio computador. O **controle dos pais** (histÃ³rico, horÃ¡rio, filtro, alerta) estÃ¡ no [roadmap](ROADMAP.md). NÃ£o precisa saber nada de tecnologia: Ã© sÃ³ ler.

## ðŸ“– Guia

Guia completo (landing + passo a passo): **https://inematds.github.io/robo-ia-crianca/guia/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/shorts/2td4u5iq3MU

## O que tem no repositÃ³rio

| Arquivo | Para quÃª |
|---|---|
| [`guia/`](guia/) | O guia em PT, EN e ES (GitHub Pages) |
| [`docs/checklist.md`](docs/checklist.md) | Checklist para imprimir: antes de comprar e se jÃ¡ comprou |
| [`docs/cerebro-local.md`](docs/cerebro-local.md) | Roteiro tÃ©cnico **a testar** para rodar o cÃ©rebro do robÃ´ em casa |
| [`kit-educador/`](kit-educador/) | Aula de 30 min para 6â€“12 anos + [folhas para imprimir](https://inematds.github.io/robo-ia-crianca/kit-educador/imprimir.html) (PT/EN/ES) |
| [`vigia/`](vigia/) | Vigia de rede: com quem o robÃ´ conversa e quanto manda (`./teste.sh` roda sem robÃ´) |
| [`ROADMAP.md`](ROADMAP.md) | Etapas e o controle dos pais planejado |
| [`capa/capa.png`](capa/capa.png) | Capa do catÃ¡logo INEMA |

## O processo, do inÃ­cio ao fim

Quem faz: ðŸ§  sessÃ£o com o Nei Â· âš™ï¸ script/timer Â· ðŸ¤– `claude -p`

1. ðŸ§  **Levantamento** â€” anÃºncios de robÃ´s de IA infantis num marketplace brasileiro, pesquisas pÃºblicas sobre brinquedos de IA e projetos abertos (xiaozhi-esp32-server, OpenToys). Separar o que Ã© confirmado do que Ã© provÃ¡vel.
2. âš™ï¸ **Capa e hero** â€” `node ~/.claude/skills/capa-inema/assets/gerar-capa.cjs --repo . --title "RobÃ´ de IA para crianÃ§a" --cat "SeguranÃ§a" --gerador auto --save-raw guia/assets/hero.png` (Codex image_gen; flux2-klein sÃ³ se falhar).
3. âš™ï¸ **Banners** â€” `bash ~/.claude/skills/projetos-landing-guia/assets/gerar-banner.sh` nos estilos `live` e `grade`, em PT, EN e ES (6 imagens em `guia/assets/`). Conferir o texto de cada uma.
4. ðŸ§  **Guia PT** â€” `guia/index.html`, a partir do template da skill `projetos-landing-guia`.
5. âš™ï¸ **TraduÃ§Ã£o** â€” `guia/en/` e `guia/es/` e os READMEs pelo tradutor central: `cat pedido.txt | ~/projetos/wifi/scripts/inema-traduz`.
6. ðŸ§  **Docs** â€” `docs/checklist.md` e `docs/cerebro-local.md`.
7. ðŸ¤– **Revisor independente** â€” agente novo lÃª o guia com a lista fixa da skill.
8. ðŸ§  **Publicar** â€” `git push`; o GitHub Actions (`.github/workflows/pages.yml`) publica o Pages. Conferir `/guia/`, `/guia/en/`, `/guia/es/` com HTTP 200.
9. ðŸ§  **Kit do educador** â€” `kit-educador/aula.md` + `kit-educador/imprimir.html` (cartaz, atividade, bilhete); EN/ES em `kit-educador/en/` e `es/` pelo tradutor central.
10. âš™ï¸ **Vigia de rede** â€” `cd vigia && ./teste.sh` (7 testes com captura inventada); ao vivo: `./hotspot.sh --ligar` â†’ `sudo python3 vigia_robo.py --iface <placa> --ip <robÃ´>`.
11. ðŸ§  **Teste do cÃ©rebro em casa** (pendente) â€” comprar um Bean Bun, abrir, seguir `docs/cerebro-local.md` e atualizar guia + docs com o resultado.
12. ðŸ§  **Controle dos pais** (planejado) â€” ver [`ROADMAP.md`](ROADMAP.md); depende do passo 11.
13. ðŸ§  **Portal e Telegram** â€” feitos fora deste repo (portal inema.club, tÃ³pico INEMA.ROBOT).

## Aviso

ConteÃºdo educativo do INEMA. NÃ£o citamos marcas de vendedores nem links de anÃºncios. O caminho "cÃ©rebro em casa" ainda nÃ£o foi testado pelo INEMA.

---
[INEMA.CLUB](https://inema.club)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>