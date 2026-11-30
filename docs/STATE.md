# Estado atual

Atualizar ao fim de cada fase. Última foto: 2026-11-18.

## Rodar

```bash
npm install          # também copia o WASM do MediaPipe para public/mediapipe
npm run dev          # http://localhost:5173
npm test             # filtro One Euro, gestos, os 6 mundos e o loop completo de mergulhos
npm run build && npm run preview   # build de produção com os mesmos headers (CSP) da Vercel
```

Parâmetros de depuração: `?debug` (FPS, draw calls, estado; expõe `window.cv`), `?q=0..3` (fixa a qualidade), `?layer=city` (começa num mundo), `?lang=en`.

## Mapa do código

| Pasta | O quê |
|---|---|
| `src/engine/layers.ts` | Contrato da camada, ordem do loop, carregamento por chunk |
| `src/engine/dive.ts` | Máquina de estados do mergulho, reset de escala, revelação final |
| `src/engine/orbit.ts` | Câmera orbital amortecida; `rebase()` é o floating origin |
| `src/engine/particles.ts` | Pool único de partículas, morph na GPU |
| `src/engine/holo.ts`, `stage.ts` | Materiais de holograma (TSL), bloom, scanlines, qualidade adaptativa |
| `src/layers/*.ts` | Os 6 mundos procedurais (oficina, cidade, sala, máquina, cristal, galáxia) |
| `src/input/` | Mouse/toque/teclado, gestos, One Euro, worker do MediaPipe |

## Pendências

- [x] **CNPJ da MNS Tech** no Aviso de Privacidade (69.668.730/0001-61, mesma redação da Quitéria).
- [x] **Marca MNS Tech** refinada (`brand/`: ">_ mns.tech" em traço único desenhado, versões escura, clara, animada e ícone; `brand/generate.py` gera tudo). As partículas da revelação desenham essa marca (`src/engine/mark.json`).
- [x] Gestos com webcam real: calibrados com duas gravações do dono e aprovados por ele ("agora ficou bom").
- [ ] Testar **WebGPU** numa GPU de verdade e o **celular** num aparelho real (só emulação até agora).
- [ ] Ativar **Speed Insights** e **Web Analytics** no painel da Vercel (projeto cubevision).
- [ ] Geração procedural roda na thread principal (cada mundo leva poucos ms); mover para Worker se passar de ~16 ms.
- [ ] `knip` no CI e link no mnstech.com.br.
