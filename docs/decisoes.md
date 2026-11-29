# Kobalt Linux: decisões e questões em aberto

As decisões que afetam o gerenciador de pacotes também ficam registradas no KPB
(`~/Projetos/KPB/docs/decisoes.md`), com referência para cá.

## Decidido

| # | Data | Decisão |
|---|---|---|
| K1 | 2026-11-27 | Sistema de init: **OpenRC**. (KPB: D28) |
| K2 | 2026-11-27 | **Faixas de UID/GID**: 0 root; 1–99 fixos do Kobalt; 100–999 dinâmicos para serviços, alocados de cima para baixo; 1000–60000 humanos; 60001–64999 fixos de serviços (K7); 65534 `nobody`/`nogroup`; 100000+ subordinados para containers. Valores gravados em `/etc/login.defs`. Contas fixas vêm do `kobalt-filesystem` via `sysusers.d` (K9), e IDs fixos nunca são reaproveitados. ([contas](contas.md)) |
| K3 | 2026-11-27 | `kpb-user` tem **UID/GID fixo**. |
| K4 | 2026-11-27 | **Sem padrão entre `sudo` e `doas`.** Os dois existem como pacotes independentes, podem coexistir e nenhum é instalado por padrão. Cada usuário escolhe o seu. O grupo `wheel` continua sendo o grupo de administradores para ambos. |
| K5 | 2026-11-27 | **Princípio: personalizável, em troca de ser manual.** O Kobalt não automatiza escolhas de configuração no lugar do usuário. Situações como obter acesso administrativo após a instalação ou habilitar `sudo`/`doas` para o `wheel` são resolvidas por **documentação ao usuário**, não por automação. Pacotes trazem configurações conservadoras (ex.: regra do `wheel` comentada). |
| K6 | 2026-11-27 | **Numeração das contas do núcleo**: a do LFS 12.4, com `users` = 100 (e não 999). `messagebus` e `uuidd` saem da lista fixa e viram contas de serviço. ([contas](contas.md)) |
| K7 | 2026-11-27 | **Faixa 60001–64999 para contas fixas de serviços**, com registro central (ideia do Debian). Serviços continuam dinâmicos por padrão. |
| K8 | 2026-11-27 | **Contas de serviço como pacotes** (ideia do Gentoo, GLEP 81): cada pacote de conta traz só um `sysusers.d`, e quem usa a conta depende dele. Detalhes em [contas](contas.md). |
| K9 | 2026-11-27 | **Pacote único `kobalt-filesystem`** (no modelo do Arch), com a estrutura de diretórios e as contas do núcleo via `sysusers.d`. Por enquanto, nenhum pacote leva o sufixo `-base`. |
| K10 | 2026-11-27 | O `/etc/login.defs` pertence ao pacote **`shadow`**, cuja receita grava as faixas do Kobalt. |
| K11 | 2026-11-27 | **Nomes dos pacotes de conta** no padrão do Gentoo: `acct-user-<nome>` e `acct-group-<nome>`. O `acct-user-<nome>` depende dos `acct-group-*` dos grupos a que o usuário pertence, inclusive o primário. |
| K12 | 2026-11-27 | O `kpb-user` **não tem home persistente**: a home no `passwd` é `/dev/null`. Cada build recebe um `HOME` descartável (KPB: D33). |
| K13 | 2026-11-28 | **Rolling release.** Não há garantia de coerência entre combinações de versões no repositório, e a verificação fica com o cliente (KPB: D36). Atualizações parciais não são suportadas. |
| K14 | 2026-11-27 | **Diretórios de runtime** dos serviços são criados com `checkpath` no `start_pre()` do script OpenRC. Os `tmpfiles.d` do upstream são aplicados por uma ferramenta `tmpfiles` independente, executada por um serviço de boot do OpenRC e por um hook `PostTransaction` do KPB (KPB: D29). |
| K15 | 2026-11-28 | **Receitas sob 0BSD**, como no Arch: KPBUILDs, scripts `.install`, hooks, `sysusers.d` e demais arquivos de empacotamento do Kobalt. Qualquer um pode reaproveitá-los sem obrigações. |
| K16 | 2026-11-29 | **Documentação do Kobalt sob CC-BY-SA-4.0**, como a do KPB. O texto está em `docs/LICENSE`. |

## Em aberto

| # | Questão | Proposta |
|---|---|---|
| KQ4 | Qual ferramenta `tmpfiles` independente usar (K14) | A pesquisar |

## Para o manual do usuário

Tópicos que, pela K5, cabem à documentação e não à automação.

- Primeiro acesso administrativo: definir a senha do root e usar `su`.
- Instalar `sudo` e/ou `doas`, adicionar o usuário ao `wheel` e habilitar a regra comentada na configuração.
- Resgate do KPB: usar o `kpb-static` quando o `kpb` dinâmico quebrar após uma atualização (KPB: D41).
