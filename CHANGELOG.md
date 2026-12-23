# Caligo Modeler: histórico

## 1.0.0 (2026-12-23)

Primeira versão estável, assinada com a chave de produção da Kizuri Studio.

- Manual completo integrado com 14 capítulos e tutorial passo a passo para iniciantes.
- Atualizações pelo próprio aplicativo em Ajuda > Atualizações, com verificação SHA-256 e instalação via FileProvider.
- Verificação silenciosa de atualizações ao abrir o aplicativo.
- Importação de modelos em segundo plano com aviso de progresso.
- Limites seguros de importação: arquivo até 384 MB, 2 milhões de vértices e 1,5 milhão de triângulos.
- Leitura de GLB e GLTF com streaming do disco e acesso direto a acessores.
- Renderização de malhas densas com superfície indexada, vértices suavizados compartilhados e buffers diretos para o OpenGL.
- Limites para wireframe, silhuetas e pontos em malhas muito densas.
- Autosave protegido: pausa em cenas pesadas e durante importações, descarte de autosave acima de 96 MB ou corrompido na abertura.
- Pilha de desfazer limitada a 64 passos e 160 MB.
- Animação de abertura própria com grade em perspectiva, cubo wireframe, anéis de gizmo e assinatura Kizuri Studio.
- Avisos de erro em português no núcleo C++, sem encerrar o aplicativo por falta de memória.
