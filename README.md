# Caligo Modeler

Modelador 3D poligonal para Android, feito pela Kizuri Studio. Aplicativo nativo em Kotlin e C++ com renderização OpenGL ES 3.2.

Este é o canal oficial de versões estáveis do Caligo Modeler.

## Baixar

Última versão estável:

https://github.com/KizuriStudio/releases/releases/latest/download/CaligoModeler.apk

Versão atual: **1.0.0** (código 10000)

Requisitos: Android 8.0 (API 26) ou superior com OpenGL ES 3.2. O aplicativo abre em modo paisagem.

## Instalar

1. Baixe o arquivo `CaligoModeler.apk` no aparelho.
2. Ao abrir o arquivo, permita a instalação de aplicativos desconhecidos para o navegador ou gerenciador de arquivos usado no download.
3. Confirme a instalação.

Quem participou dos testes com versões de desenvolvimento precisa desinstalar essa versão antes de instalar a 1.0.0, porque a chave de assinatura de produção é diferente. Arquivos exportados em `Downloads/CaligoModeler` não são apagados ao desinstalar o aplicativo.

Depois de instalada a versão estável, as próximas atualizações podem ser baixadas e instaladas pelo próprio aplicativo em **Ajuda > Atualizações**. O aplicativo também verifica o canal oficial ao abrir e avisa quando há uma versão nova.

## Novidades da 1.0.0

- **Manual completo integrado**: 14 capítulos em Ajuda > Manual completo, com primeiros passos, navegação, seleção, transformação, modelagem de malha, modificadores, cores e materiais, luzes e câmera, importar e exportar, projetos e autosave, atualizações, mouse e caneta, tutorial do primeiro modelo passo a passo e solução de problemas.
- **Atualizações pelo aplicativo**: verificação no canal oficial, leitura das novidades, download com conferência SHA-256 e instalação pelo instalador do Android. Projetos salvos e autosave são mantidos.
- **Modelos pesados sem travar**: importação em segundo plano com aviso de progresso e limites seguros (arquivo até 384 MB, 2 milhões de vértices e 1,5 milhão de triângulos). Acima disso o aplicativo explica o motivo e mantém a cena atual.
- **Renderização otimizada para malhas densas**: superfície indexada com vértices suavizados compartilhados, buffers diretos entre o núcleo C++ e o OpenGL e limites para wireframe, silhuetas e pontos em malhas muito pesadas.
- **Autosave protegido**: pausa em cenas pesadas e durante importações, descarte de autosaves grandes ou corrompidos na abertura e histórico de desfazer com limite de memória.
- **Animação de abertura própria**: grade em perspectiva, cubo wireframe montado aresta por aresta, anéis de gizmo e assinatura Kizuri Studio. Toca em toda abertura do aplicativo e não pode ser pulada por toque ou botão voltar.
- **Assinatura de produção**: builds estáveis assinadas com chave própria da Kizuri Studio, separada das versões de teste.

## Recursos

- Primitivas: cubo, esfera, cilindro, cone, toro e plano.
- Modos de edição: Objeto, Vértice, Aresta e Face.
- Seleção por toque, caixa de seleção, substituir, somar, subtrair, seleção encadeada, expandir, encolher, loop e anel de arestas.
- Transformação com gizmo 3D, trava de eixo, valor exato, snap e edição proporcional.
- Operações de malha: extrudar, extrudar individual, inserir face, inserir região, bisel com segmentos, girar perfil, criar ponte, cortar com linha, subdividir, loop cut, mesclar, dissolver, suavizar vértices, solidificar, fundir por distância, apagar, inverter e recalcular normais.
- Modificadores não destrutivos: Espelho com cortar no plano, Array, Subdivisão, Solidificar, Triangular, Bisel e Booleano.
- Cor por objeto com seletor HSV, rugosidade, metalicidade e sombreamento plano, automático ou suave.
- Cena com até 8 luzes dinâmicas (ponto, sol e spotlight), marcadores no viewport e câmera da cena.
- Importação OBJ, STL, GLB e GLTF com materiais PBR e exportação OBJ, STL, GLB e PNG do viewport.
- Suporte a mouse e caneta, histórico de desfazer e refazer, autosave e recuperação de sessão.
- Manual completo e guia rápido integrados, em português.

## Segurança e privacidade

O aplicativo não coleta dados pessoais e funciona sem conexão. A verificação de atualizações acessa apenas o manifesto e o APK deste canal oficial.

O download de atualização é conferido por SHA-256 antes de abrir o instalador do Android, que sempre pede confirmação antes de instalar.

## Licença

Software proprietário da Kizuri Studio. Todos os direitos reservados. Consulte o arquivo `LICENSE`.

Site: https://www.kizuri-studio.me/
