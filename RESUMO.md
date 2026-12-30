# RESUMO — Sinuca PS3

## Checkpoint 01 — Estrutura inicial

### Já funciona
- Repositório inicializado para o projeto nativo PS3 em C/PSL1GHT.
- Identidade do aplicativo definida: `SINP00001`.
- Estrutura preparada para compilação automatizada e geração de PKG.

### Falta
- Implementar inicialização gráfica RSX e desenhar mesa/bolas.
- Validar toolchain PSL1GHT e gerar ELF/SELF/PKG.
- Testar no RPCS3 e, principalmente, no PS3 real.
- Implementar controles, física, caçapas, regras e adversário.

### Bugs conhecidos / riscos
- Ainda não há executável nem PKG neste checkpoint.
- O pipeline depende da disponibilidade da imagem Docker `ps3dev/ps3dev:latest` e da versão atual do PSL1GHT.
- RPCS3 não está disponível neste ambiente para execução direta.

## Regra de checkpoint
Nunca substituir este checkpoint por um novo antes de salvar o estado seguinte.