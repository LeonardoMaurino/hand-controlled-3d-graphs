# MathAR: gráficos 3D controlados com as mãos

Inspirado nas interações do Tony Stark com os projetos holográficos dele. A webcam acompanha suas mãos e você gira, aproxima e altera um gráfico 3D sem encostar no mouse.

## O que dá pra ver

- **Equação:** digite uma função de x e y (a inicial é `sin(x * k) * cos(y * k)`)
- **Pêndulo** e **gravidade**
- **Seus modelos 3D**, em `.glb` ou `.gltf`

## Gestos

| Mão | Movimento | O que faz |
|---|---|---|
| Esquerda | mover a mão | gira o gráfico |
| Direita | pinça com os dedos | zoom |
| Direita | subir ou descer a mão | aumenta ou diminui o parâmetro `k` |

## Como rodar

Precisa de Node.js e uma webcam.

```bash
npm install
npm run dev
```

Abra o endereço que aparecer no terminal e libere a câmera.

## Feito com

React, TypeScript, Three.js, MediaPipe Hands, math.js e Vite.
