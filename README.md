ï»¿# RobêÂ´ de IA para crianêÂ§a: o que vocêÂª precisa saber antes de comprar

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![RobêÂ´ de IA para crianêÂ§a](guia/assets/banner.jpg)](https://inematds.github.io/robo-ia-crianca/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Este guia explica os robêÂ´s de IA baratos para crianêÂ§a que aparecem nos marketplaces brasileiros. Eles nêÂ£o têÂªm inteligêÂªncia dentro: gravam a voz (e, em alguns modelos, a imagem) e mandam pela internet para serviêÂ§os de IA na China, que respondem em voz. Aqui vocêÂª vêÂª os riscos, um checklist para usar antes de comprar, os cuidados se jêÂ¡ comprou, um **kit do educador** (aula de 30 min com cartaz, atividade e bilhete), um **vigia de rede** que mostra com quem o robêÂ´ conversa e um caminho, ainda a testar, para que o "cêÂ©rebro" rode no seu prêÂ³prio computador. O **controle dos pais** (histêÂ³rico, horêÂ¡rio, filtro, alerta) estêÂ¡ no [roadmap](ROADMAP.md). NêÂ£o precisa saber nada de tecnologia: êÂ© sêÂ³ ler.

## ê°Å¸ââ Guia

Guia completo (landing + passo a passo): **https://inematds.github.io/robo-ia-crianca/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/shorts/2td4u5iq3MU

## O que tem no repositêÂ³rio

| Arquivo | Para quêÂª |
|---|---|
| [`guia/`](guia/) | O guia em PT, EN e ES (GitHub Pages) |
| [`docs/checklist.md`](docs/checklist.md) | Checklist para imprimir: antes de comprar e se jêÂ¡ comprou |
| [`docs/cerebro-local.md`](docs/cerebro-local.md) | Roteiro têÂ©cnico **a testar** para rodar o cêÂ©rebro do robêÂ´ em casa |
| [`kit-educador/`](kit-educador/) | Aula de 30 min para 6ê¢â¬â12 anos + [folhas para imprimir](https://inematds.github.io/robo-ia-crianca/kit-educador/imprimir.html) (PT/EN/ES) |
| [`vigia/`](vigia/) | Vigia de rede: com quem o robêÂ´ conversa e quanto manda (`./teste.sh` roda sem robêÂ´) |
| [`ROADMAP.md`](ROADMAP.md) | Etapas e o controle dos pais planejado |
| [`capa/capa.png`](capa/capa.png) | Capa do catêÂ¡logo INEMA |

## O processo, do inêÂ­cio ao fim

Quem faz: ê°Å¸Â§Â  sessêÂ£o com o Nei êÂ· ê¢Å¡â¢ê¯Â¸Â script/timer êÂ· ê°Å¸Â¤â `claude -p`

1. ê°Å¸Â§Â  **Levantamento** ê¢â¬â anêÂºncios de robêÂ´s de IA infantis num marketplace brasileiro, pesquisas pêÂºblicas sobre brinquedos de IA e projetos abertos (xiaozhi-esp32-server, OpenToys). Separar o que êÂ© confirmado do que êÂ© provêÂ¡vel.
2. ê¢Å¡â¢ê¯Â¸Â **Capa e hero** ê¢â¬â `node ~/.claude/skills/capa-inema/assets/gerar-capa.cjs --repo . --title "RobêÂ´ de IA para crianêÂ§a" --cat "SeguranêÂ§a" --gerador auto --save-raw guia/assets/hero.png` (Codex image_gen; flux2-klein sêÂ³ se falhar).
3. ê¢Å¡â¢ê¯Â¸Â **Banners** ê¢â¬â `bash ~/.claude/skills/projetos-landing-guia/assets/gerar-banner.sh` nos estilos `live` e `grade`, em PT, EN e ES (6 imagens em `guia/assets/`). Conferir o texto de cada uma.
4. ê°Å¸Â§Â  **Guia PT** ê¢â¬â `guia/index.html`, a partir do template da skill `projetos-landing-guia`.
5. ê¢Å¡â¢ê¯Â¸Â **TraduêÂ§êÂ£o** ê¢â¬â `guia/en/` e `guia/es/` e os READMEs pelo tradutor central: `cat pedido.txt | ~/projetos/wifi/scripts/inema-traduz`.
6. ê°Å¸Â§Â  **Docs** ê¢â¬â `docs/checklist.md` e `docs/cerebro-local.md`.
7. ê°Å¸Â¤â **Revisor independente** ê¢â¬â agente novo lêÂª o guia com a lista fixa da skill.
8. ê°Å¸Â§Â  **Publicar** ê¢â¬â `git push`; o GitHub Actions (`.github/workflows/pages.yml`) publica o Pages. Conferir `/guia/`, `/guia/en/`, `/guia/es/` com HTTP 200.
9. ê°Å¸Â§Â  **Kit do educador** ê¢â¬â `kit-educador/aula.md` + `kit-educador/imprimir.html` (cartaz, atividade, bilhete); EN/ES em `kit-educador/en/` e `es/` pelo tradutor central.
10. ê¢Å¡â¢ê¯Â¸Â **Vigia de rede** ê¢â¬â `cd vigia && ./teste.sh` (7 testes com captura inventada); ao vivo: `./hotspot.sh --ligar` ê¢â â `sudo python3 vigia_robo.py --iface <placa> --ip <robêÂ´>`.
11. ê°Å¸Â§Â  **Teste do cêÂ©rebro em casa** (pendente) ê¢â¬â comprar um Bean Bun, abrir, seguir `docs/cerebro-local.md` e atualizar guia + docs com o resultado.
12. ê°Å¸Â§Â  **Controle dos pais** (planejado) ê¢â¬â ver [`ROADMAP.md`](ROADMAP.md); depende do passo 11.
13. ê°Å¸Â§Â  **Portal e Telegram** ê¢â¬â feitos fora deste repo (portal inema.club, têÂ³pico INEMA.ROBOT).

## Aviso

ConteêÂºdo educativo do INEMA. NêÂ£o citamos marcas de vendedores nem links de anêÂºncios. O caminho "cêÂ©rebro em casa" ainda nêÂ£o foi testado pelo INEMA.

---
[INEMA.CLUB](https://inema.club)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>