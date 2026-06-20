# WebGL Template — base para sites estilo Awwwards/3D

Template de partida em **React + Vite + Three.js (React Three Fiber) + GSAP**,
a mesma stack usada na maioria dos sites premiados com efeitos 3D/WebGL que
você vê em portfólios e reels (Awwwards, FWA, etc).

## O que já vem pronto

- Hero section em tela cheia com uma cena 3D (`src/three/Scene.jsx`):
  um "blob" orgânico que distorce e segue o mouse, + partículas de fundo.
- Animação de entrada do texto (fade + slide) com GSAP.
- Layout responsivo básico, tipografia grande, fundo escuro (visual comum
  nesse estilo de site).
- Seções de conteúdo normais (HTML, fora do Canvas) abaixo da hero.

## Como rodar

Pré-requisito: Node.js 18 ou superior instalado na sua máquina.

```bash
npm install
npm run dev
```

Abre em `http://localhost:5173`.

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

A pasta `dist/` gerada pode ser hospedada em **Vercel**, **Netlify**,
**GitHub Pages** ou qualquer hosting estático.

## Como customizar

### Trocar o blob por um modelo 3D seu (.glb)
1. Exporte um modelo `.glb` do Blender (ou baixe um pronto, ex: Sketchfab,
   respeitando a licença).
2. Coloque o arquivo em `public/models/seu-modelo.glb`.
3. Em `src/three/Scene.jsx`, troque o componente `Blob` por:

```jsx
import { useGLTF } from '@react-three/drei'

function MeuModelo() {
  const { scene } = useGLTF('/models/seu-modelo.glb')
  return <primitive object={scene} scale={1} />
}
```

### Animações de scroll mais avançadas (ScrollTrigger)
O GSAP tem um plugin chamado `ScrollTrigger` (registro separado, licença
gratuita para a maioria dos usos). Para ativar:

```bash
npm install gsap
```
(já incluso) e no topo de `App.jsx`:

```js
import { ScrollTrigger } from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)
```

Aí cada seção pode animar conforme entra na viewport, em vez de tudo
disparar junto no carregamento.

### Cores e tipografia
Tudo centralizado em `src/styles.css`. As cores roxas (`#7c5cff`, `#a78bfa`)
são só um ponto de partida — troque pela identidade da marca do projeto.

### Performance
- Em mobile, considere reduzir `count` das partículas em `Scene.jsx`.
- Use `<Canvas dpr={[1, 2]}>` para limitar a resolução em telas retina.
- Modelos `.glb` pesados: comprima com `gltf-pipeline` ou Draco antes de usar.

## Estrutura de pastas

```
webgl-template/
├── src/
│   ├── three/
│   │   └── Scene.jsx       ← toda a cena 3D fica isolada aqui
│   ├── App.jsx              ← layout, hero, animações GSAP
│   ├── main.jsx              ← entrypoint React
│   └── styles.css
├── public/                   ← coloque modelos .glb, texturas, etc aqui
├── index.html
├── package.json
└── vite.config.js
```

## Referências de inspiração (mesmo nível dos reels)

- awwwards.com/websites/three-js/
- awwwards.com/websites/webgl/
- threejs.org/examples (galeria oficial)
- Estúdios: Little Workshop, Merci-Michel, Active Theory, Bruno Simon
