# Próxima sessão — por onde retomar

O projeto está concluído. Em 2026-10-16 a Fase 7 pôs o AutoOk para dispensar o aviso de partida da
central do Civic 2017 EXL BR (`1.F187.16`, Mitsubishi, Android 4.2.2). Em 2026-10-29 a Fase 10 tirou
o aviso do fluxo de boot com um patch no `DaLauncher.apk`, e a Fase 10.1 reduziu a tela Eco
intermediária para ~1 s. O CarPlay projeta, a navegação funciona e a semana estável foi confirmada em
2026-11-07.

**A primeira consulta é sempre o [`MAPA.md`](MAPA.md).** Ele reflete o estado real da central e é mais
atual que qualquer outro doc. Este arquivo só aponta caminhos.

## O que está no carro

| O quê | Onde | MAPA |
|---|---|---|
| `DaLauncher.apk` com 2 patches smali (Fase 10.1, md5 `655c01a3…`) | `/system/vendor/app/` | §10.3 |
| `AutoOk.apk` v0.5.4, mantido como rede de segurança | `/system/app/` | §10.1 |
| `su` setuid (hoje é KingoSU) | `/system/xbin/` | §10.2 |

Tudo entrou por EvilValet, com o pacote OTA `SwUpdate.mdt` assinado com a testkey AOSP, que a recovery
da nossa safra aceita (MAPA §10.4 e §13.3).

## Documentação

| Onde | O que tem |
|---|---|
| [`MAPA.md`](MAPA.md) | Atlas da central: partições, APKs, services, nossas modificações, bugs e timeline |
| [`fase10-deploy-2026-10-29/README.md`](fase10-deploy-2026-10-29/README.md) | Deploy da Fase 10 e da 10.1, gates e rollback |
| [`fase7-deploy-2026-10-16/`](fase7-deploy-2026-10-16/) | Deploy do AutoOk: receita do OTA, APK, manutenção e dumps |
| [`raio-x/`](raio-x/) | Catálogo da plataforma (AIDL, broadcasts, providers, sysprops) e RE dos services |

## Perguntas frequentes de retomada

### "Quero atualizar o APK (mudar coord, mudar activity, mudar delay)"

→ [`fase7-deploy-2026-10-16/05-manutencao-e-futuro.md § Rebuild + redeploy do APK`](fase7-deploy-2026-10-16/05-manutencao-e-futuro.md#rebuild--redeploy-do-apk)

### "O aviso voltou" ou "APK parou de funcionar"

→ MAPA §10.3 (confira o md5 do `DaLauncher.apk`) e
[`fase7-deploy-2026-10-16/05-manutencao-e-futuro.md § Troubleshooting`](fase7-deploy-2026-10-16/05-manutencao-e-futuro.md#troubleshooting)

### "Preciso desfazer o que fizemos"

São dois rollbacks diferentes (seção [Rede de segurança](#rede-de-segurança)).

### "A Honda atualizou a central e o APK sumiu"

→ [`fase7-deploy-2026-10-16/05-manutencao-e-futuro.md § Após atualização OTA Honda`](fase7-deploy-2026-10-16/05-manutencao-e-futuro.md#após-atualização-ota-honda)

### "Preciso entender como EvilValet funciona na nossa safra"

→ [`fase7-deploy-2026-10-16/03-build-ota-receita.md § Fundamentos EvilValet`](fase7-deploy-2026-10-16/03-build-ota-receita.md#fundamentos-evilvalet)

### "Preciso dos dados técnicos da central (build.props, partições, etc.)"

→ MAPA §1 a §9 e [`fase7-deploy-2026-10-16/02-descobertas-tecnicas.md`](fase7-deploy-2026-10-16/02-descobertas-tecnicas.md)

### "Quero fazer um dump atualizado do /system (depois de update, por exemplo)"

→ [`fase7-deploy-2026-10-16/06-dumps-obtidos.md § Como re-dumpar`](fase7-deploy-2026-10-16/06-dumps-obtidos.md#como-re-dumpar).
Para as partições inteiras, `tooling/scripts/prepare-pendrive-dump-raw.sh`.

### "Quero logs ou um diagnóstico do carro"

`sudo ./tooling/scripts/prepare-pendrive-diagnostic.sh /dev/sdX` monta o pacote que copia o log do
AutoOk, as prefs do DaLauncher, os `persist.*` e os tombstones para o pendrive, sem mexer no
`/system`. **Log cru do carro nunca entra no repo, porque o logcat traz o VIN.** Ele fica em
`~/backup-honda-civic-g10/`.

### "Quero ADB"

→ MAPA §17.20 (pacotes `enable-adb` e `disable-adb`). Com o ADB ativo, a porta da frente fica como
dispositivo e o CarPlay provavelmente para (não testado).

### "O CarPlay sem fio parou"

→ MAPA §13.6. Para a central, o adaptador é um iPhone com fio na porta da frente.

## Credenciais técnicas (sumário)

| Campo | Valor |
|---|---|
| Rom type (chave do EvilValet) | `0040` |
| Device | `vcm30t30` (Tegra 3) |
| DA version | `1.F187.16` |
| Combo cold boot | `AUDIO 5s` + confirmar reiniciar |
| Botão OK do Aviso | X=400, Y=350 (tela 800×480) |
| Activity do Aviso | `com.mitsubishielectric.ada.app.dalauncher/.OpeningDivideActivity` |
| Partição /system | `/dev/block/platform/sdhci-tegra.3/by-name/APP` (= mmcblk0p3) |
| Testkey AOSP SHA-256 | `A4:0D:A8:0A:59:D1:70:CA:A9:50:CF:15:C1:8C:45:4D:47:A3:9B:26:98:9D:8B:64:0E:CD:74:5B:A7:1B:F5:DC` |

## Rede de segurança

Antes de qualquer mudança no `/system`, o rollback certo tem que estar construído. São dois:

| Para desfazer | Comando |
|---|---|
| Fase 10 (volta o `DaLauncher.apk` original, o aviso reaparece) | `sudo ./tooling/scripts/prepare-pendrive-rollback.sh /dev/sdX tooling/ota-build/output-dalauncher-restore` |
| AutoOk (remove `AutoOk.apk` e `su`, ou seja, tira o root) | `sudo ./tooling/scripts/prepare-pendrive-rollback.sh /dev/sdX` |

O script usa o build mais novo da pasta. Se a pasta do rollback do AutoOk estiver vazia, gere com
`python3 tooling/ota-build/build-rollback.py`.

No carro, o pendrive vai na porta da frente com a chave em ON. Não dê partida com o pendrive na
porta, porque a partida corta a USB da frente por ~1 s (MAPA §13.6).

## Fases anteriores do projeto

Preservadas em `docs/`:

- `fase1-reconhecimento/`: primeiro reconhecimento da central
- `fase3-adb/`: tentativas (infrutíferas) de habilitar ADB via passcord
- `fase4-analise-estatica/`: análise do HondaHack.apk e do framework Mitsubishi
- `fase5-apk/`: build do APK auto-OK
- `pesquisa-rotas-sem-adb-2026-10-15.md`: as 8 rotas avaliadas antes da Fase 7
- `fase7-deploy-2026-10-16/`: deploy do AutoOk
- `whitelist-mitsubishi-2026-10-19.md`: whitelist do AppManager (efeito cosmético)
- `fase10-pre-planejamento-2026-10-20.md`, `fase10-decisao-rotas-2026-10-23.md`,
  `fase10-execucao-2026-10-27.md` e `fase10-deploy-2026-10-29/`: Fase 10

## Trabalhos abertos (atualizado em 2026-12-08)

**Decisões opcionais**
- Remover o AutoOk. A Fase 10 já tira o aviso e a semana estável passou. O rollback do AutoOk também
  remove o `su` e, com ele, o root.
- Se o AutoOk ficar, trocar o `su` KingoSU pelo SR1 oficial no próximo rebuild. O binário já está em
  `tooling/ota-build/bin/su`, fora do git (MAPA §10.2).

**Nunca testado no carro**
- O pacote `enable-adb` (MAPA §17.20).
- Partida a frio com o adaptador do CarPlay sem fio. As sessões medidas foram volta do LP0 (MAPA §13.6).
- `am start` das telas dos Diag APKs via `su` ([`raio-x/06-diag-apks.md`](raio-x/06-diag-apks.md)).

**Registrado, sem ação**
- SIGSEGV do `crmtouchserver` na volta do LP0, bug do firmware da Mitsubishi (MAPA §17.21).
- Fase 9 (AutoOk sem polling de logcat para a ré) suspensa, porque não existe broadcast de entrada
  da ré ([`raio-x/09-camera-re.md`](raio-x/09-camera-re.md)).
- A página de configuração do adaptador do CarPlay saiu do ar depois da atualização de firmware de
  2026-12-07, e não há outro caminho conhecido para mudar as opções dele (MAPA §13.6).

O roadmap original de 2026-10-16 fica em
[`fase7-deploy-2026-10-16/05-manutencao-e-futuro.md § Roadmap futuro`](fase7-deploy-2026-10-16/05-manutencao-e-futuro.md#roadmap-futuro),
como histórico. Os itens de baixo risco entraram no AutoOk v0.2.0 e o patch do DaLauncher virou a
Fase 10.
