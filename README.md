# Mix Editor

Mod Geode para Geometry Dash. O `mod.json` descreve um botão no menu de pausa que mistura o editor com o nível em execução.

## Estrutura

- `src/main.cpp` e `src/Warudo.cpp`: código-fonte do mod.
- `mod.json`: metadados do pacote.
- `CMakeLists.txt`: configuração CMake (mínimo 3.21) e integração com o SDK via `GEODE_SDK`.
- `.github/workflows/build.yml`: workflow atual compila o alvo Android64 em pushes e manualmente. Embora o manifesto declare plataformas adicionais, este workflow não as compila.

Instruções de compilação local não estão documentadas no repositório.
