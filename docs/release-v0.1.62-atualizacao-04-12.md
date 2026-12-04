Atualização de 04/12 do **B3deko 0.1.62**, publicada em 04/12 dentro da própria [v0.1.62-installer](https://github.com/ramonDias07/Budokai3-nx/releases/tag/v0.1.62-installer) (sem release nova). Acrescenta um arquivo de nomes das conquistas para lojas de ports como a [PortZone](https://github.com/JohnUzoka/portzone-nx).

## Novidade

- A cada início, o port grava `/switch/B3deko/budokai3/achievements/names.toml`, ao lado do arquivo de conquistas desbloqueadas (`4E4D0856.toml`). Ele traz, para cada conquista, o nome, a descrição, o texto de bloqueada e os pontos, em inglês, alemão, francês, italiano e espanhol, lidos do próprio jogo. Assim a PortZone mostra as conquistas pelo nome, e não só quantas foram desbloqueadas.
- O arquivo só é regravado quando o conteúdo muda. O log (se ligado) tem a linha `[achievements] names.toml: 43 achievements written to ...`.

Nada mais mudou em relação à 0.1.62.

## Instalação

Igual à da v0.1.62-installer. Só Windows 10/11 x64.

1. Baixe `B3deko-0.1.62.zip` (já com o B3.nro atualizado em 04/12) e extraia.
2. Rode `B3deko-Installer.exe` e escolha o seu `.iso` **USA/Japan de Xbox 360** do *Dragon Ball Z Budokai HD Collection*.
3. Copie a pasta `switch` criada em `sd\` para a raiz do cartão SD.

**Para atualizar a partir do zip anterior basta trocar o `B3.nro`** em `/switch/B3deko/`. Preserve a pasta `budokai3/` (saves) e o seu `budokai3.toml`.

## Teste no console

O código desta atualização foi testado no Switch físico: o jogo abre normalmente e grava o `names.toml` com as 43 conquistas (1000 pontos), validado como TOML.

## Reportar bugs

Podem aparecer bugs. Abra o menu rápido (`+` e `−` juntos) → **LOGS AND DIAGNOSTICS** → ligue **LOG TO FILE** → salve e reinicie o jogo → repita o problema (para defeitos de imagem, aperte também `L3 + R3` uma vez no quadro com defeito) → abra uma [issue](https://github.com/ramonDias07/Budokai3-nx/issues) anexando `/switch/B3deko/logs/` (todos os arquivos), `/switch/B3deko/budokai3.toml`, a captura `b3_deko_diag` se você fez uma e, se o console travou ou fechou o jogo, os arquivos mais recentes de `/atmosphere/crash_reports/` e `/atmosphere/fatal_reports/`. Depois, desligue **LOG TO FILE** de novo.

## Defeito conhecido

Em alguns diálogos em quadrinhos do Dragon Universe, logo depois de uma luta que termina com um especial de disputa de força, o fundo fica congelado no último quadro da luta, amarelado, e o retrato do personagem não aparece. Os textos seguem normais e o jogo continua. A causa ainda não foi provada.

## Créditos

- **NovaPowers** pelo port original para PC e pela base de recompilação ([DBZ-Budokai-3-HD-Collection](https://github.com/novapowers0/DBZ-Budokai-3-HD-Collection)).
- **Tom Clay, colaboradores do Xenia e nx-mod** pelo [ReXGlue](https://github.com/rexglue/rexglue-sdk) e pelo [ReXGlue SDK NX](https://github.com/nx-mod/rexglue-sdk-nx).
- **StevensND** pelo renderizador Deko/NFSMW ([nfsmw-nx](https://github.com/StevensND/nfsmw-nx)).
- **FurryLilManChild**, **ChanseyIsTheBest**, **masterspike52** e colaboradores pelo LoS1-nx, SA2-nx e reNut.
- **hedge-dev**, **devkitPro** e **Khronos** pelo XenosRecomp, uam e SPIRV-Cross.
- **TheRalf** pela tradução PT-BR.
- **JohnUzoka** pela PortZone e pelo formato do `names.toml`.

Créditos completos no [README](https://github.com/ramonDias07/Budokai3-nx#créditos-e-referências).
