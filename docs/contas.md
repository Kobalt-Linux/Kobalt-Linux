# Política de contas de sistema

Status: **decidido** (K2, K3, K6–K8, K11, K12). O registro de contas fixas de serviços começa vazio.

## Faixas de UID/GID

| Faixa | Uso | Quem aloca |
|---|---|---|
| 0 | `root` | Fixo |
| 1–99 | Contas **fixas do núcleo** (tabela abaixo) | Registro do Kobalt |
| 100–999 | Contas **dinâmicas** de serviços | KPB, de cima para baixo a partir de 999 |
| 1000–60000 | Usuários humanos | `useradd` |
| 60001–64999 | Contas **fixas de serviços** (registro abaixo, ideia do Debian) | Registro do Kobalt |
| 65000–65533 | Reservado | — |
| 65534 | `nobody` / `nogroup` | Fixo |
| 65535 | Inválido (`(uid_t) -1` em 16 bits) | — |
| 100000+ | Faixas subordinadas para containers (`/etc/subuid`, `/etc/subgid`) | `useradd` / administrador |

O `/etc/login.defs` pertence ao pacote **`shadow`** (K10), e a receita dele grava as faixas:

```
SYS_UID_MIN 100
SYS_UID_MAX 999
SYS_GID_MIN 100
SYS_GID_MAX 999
UID_MIN     1000
UID_MAX     60000
GID_MIN     1000
GID_MAX     60000
```

Tanto o KPB quanto o `useradd` leem esses valores, então os dois nunca alocam o mesmo número.

## Regras

1. **IDs fixos nunca são reaproveitados.** Uma conta fixa que deixar de existir tem o
   número aposentado, e os registros só crescem.
2. **As contas do núcleo vêm do `kobalt-filesystem`** (K9), declaradas em
   `usr/lib/sysusers.d/kobalt-filesystem.conf` com ID explícito. O `kobalt-filesystem` é
   o primeiro pacote do bootstrap.
3. **Serviços usam conta dinâmica por padrão.** Um serviço recebe um ID fixo na faixa
   60001–64999 quando a reprodutibilidade entre máquinas importa (dados compartilhados
   por NFS, backups restaurados em outra máquina, imagens). Cada nova entrada precisa de
   justificativa no registro.
4. **Grupos acoplados ao sistema são fixos.** O `tty` tem GID 5 porque o `devpts` é
   montado com `gid=5`.
5. **Contas de serviço são pacotes** (K8, ideia do Gentoo). Veja a seção abaixo.

## Contas do núcleo (1–99)

Numeração do LFS 12.4 (K6), com dois ajustes:

- `users` fica com **100**, e não 999. O 999 cairia no topo da faixa dinâmica.
- `messagebus` e `uuidd` **não** são contas fixas. São contas de serviço e vêm
  dos pacotes do D-Bus e do util-linux.

### Usuários

| UID | Nome | Grupo primário | Home | Uso |
|---|---|---|---|---|
| 0 | `root` | `root` | `/root` | Superusuário |
| 1 | `bin` | `bin` | `/dev/null` | Legado; dono de binários em alguns pacotes |
| 6 | `daemon` | `daemon` | `/dev/null` | Serviços genéricos legados |
| 90 | `kpb-user` | `kpb-user` | `/dev/null` | Builds do KPB (KPB: D14) |
| 65534 | `nobody` | `nogroup` | `/dev/null` | Conta sem privilégios |

### Grupos

| GID | Nome | Uso |
|---|---|---|
| 0 | `root` | |
| 1 | `bin` | Membro: `daemon` |
| 2 | `sys` | |
| 3 | `kmem` | Acesso a `/dev/mem`, `/dev/kmem` |
| 4 | `tape` | Fitas |
| 5 | `tty` | Terminais; `devpts` montado com `gid=5` |
| 6 | `daemon` | |
| 7 | `floppy` | |
| 8 | `disk` | Dispositivos de bloco |
| 9 | `lp` | Impressoras |
| 10 | `dialout` | Portas seriais |
| 11 | `audio` | Som |
| 12 | `video` | Vídeo, framebuffer, GPU |
| 13 | `utmp` | `/run/utmp`, `/var/log/wtmp` |
| 15 | `cdrom` | |
| 16 | `adm` | Leitura de logs |
| 24 | `input` | Dispositivos de entrada |
| 34 | `mail` | |
| 61 | `kvm` | `/dev/kvm` |
| 90 | `kpb-user` | Grupo do `kpb-user` |
| 97 | `wheel` | Administradores (`su`, e `sudo` ou `doas`, conforme a escolha do usuário; K4) |
| 100 | `users` | Grupo comum de usuários humanos (fica dentro da faixa dinâmica, mas o alocador pula IDs já usados) |
| 65534 | `nogroup` | |

## Registro de contas fixas de serviços (60001–64999)

Vazio por enquanto. Formato de cada entrada:

| UID | GID | Nome | Pacote | Justificativa |
|---|---|---|---|---|

**Atenção:** algumas ferramentas tratam "UID ≥ 1000" como usuário humano, por exemplo
para listar contas numa tela de login. O Debian convive com isso na faixa 60000–64999,
mas cada caso precisa ser conferido ao empacotar essas ferramentas.

## Contas de serviço como pacotes

Esta seção segue o modelo do Gentoo (GLEP 81) adaptado ao KPB:

- Cada conta de serviço é um pacote próprio cujo único conteúdo é um
  `usr/lib/sysusers.d/<nome>.conf`, com nomes `acct-user-<nome>` e `acct-group-<nome>` (K11).
- O `acct-user-<nome>` depende dos `acct-group-*` dos seus grupos, inclusive o primário.
  Exemplo: `acct-user-postgres` depende de `acct-group-postgres`.
- Os pacotes que usam a conta **dependem** do pacote da conta pelos mecanismos normais
  de dependência. Assim, a conta existe antes de qualquer arquivo com esse dono ser
  extraído, e a regra da D15 do KPB continua valendo.
- O ID vem do registro (60001–64999) quando é fixo. Sem entrada no registro, o
  `sysusers.d` usa `-` e o KPB aloca um ID dinâmico.
- Quando nenhum pacote instalado depende mais da conta, o pacote da conta vira órfão e
  pode ser removido. **A conta continua existindo** (KPB: D15), bloqueada como toda conta de serviço.
- Contas declaradas pelo `sysusers.d` do upstream, dentro do próprio pacote do serviço,
  continuam funcionando. O pacote de conta é a forma recomendada nas receitas do Kobalt,
  não uma obrigação do KPB.

## Em aberto

Nada por enquanto.

