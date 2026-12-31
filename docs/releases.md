# Histórico de versões

Esta página registra a evolução da CLI e identifica qual versão publicada esta documentação descreve.

## Versão documentada

| Campo | Valor |
| --- | --- |
| Pacote | `@centralmacatuba/cli` |
| Versão documentada | `0.1.7` |
| Estado | Publicado no npm e no GitHub Packages (`latest: 0.1.7`) |
| Publicação | `0.1.0` em 14/12/2026 às 15:36 BRT; `0.1.1` em 14/12/2026 às 16:32 BRT; `0.1.2` em 19/12/2026 às 15:18 BRT; `0.1.3` em 19/12/2026 às 22:44 BRT; `0.1.4` em 20/12/2026 às 10:58 BRT; `0.1.5` em 20/12/2026 às 19:54 BRT; `0.1.6` em 27/12/2026 às 11:24 BRT; `0.1.7` em 31/12/2026 às 10:41 BRT |
| Repositório | [centralmacatuba/cli](https://github.com/centralmacatuba/cli) |
| Branch de referência | `principal` |
| Commit de referência | `068405037a47386192a682a3a171ca9dda2210e0` |

## Mudanças cobertas

A implementação foi desenvolvida nas PRs #1–#4 e mergeada na `principal` do repositório da CLI; a `0.1.1` atualiza dependências de runtime (commander 15 e @inquirer/prompts 9) sobre a `0.1.0`, a `0.1.2` configura o cliente CM ID oficial, a `0.1.3` adiciona `--return blob|url` ao calendário, a `0.1.4` corrige a validação de ID Tokens do CM ID para ES256 a `0.1.5` migra a leitura de status para a SDK `@centralmacatuba/status` a `0.1.6` adiciona o modo de depuração `--debug`/`CM_DEBUG` e a `0.1.7` atualiza o SDK `@centralmacatuba/api` para 0.1.2 (contrato 1.2.0) com `--format 2d|3d|360` no mapa (abaixo).

- [PR #1 — Fundação da CLI](https://github.com/centralmacatuba/cli/pull/1): executáveis, configuração, API pública, CM ID e cofre local.
- [PR #2 — Grupos operacionais](https://github.com/centralmacatuba/cli/pull/2): status agregado, HOST, Mcraft, monitoramento, completion e atualização.
- [PR #3 — Wiki e Fórum](https://github.com/centralmacatuba/cli/pull/3): consultas públicas somente leitura e autocomplete contextual.
- [PR #4 — Verificação e manutenção](https://github.com/centralmacatuba/cli/pull/4): `monitor verify`, pesquisa Network, inventário de integrações, reparo seguro, inspeção de configuração e `version`.
- [PR #18 — Cliente CM ID oficial](https://github.com/centralmacatuba/cli/pull/18): `client_id` padrão passa a ser o gerado do cliente registrado no CM ID (`mBsfwLdpVGOtFgIKeRrAuTHhlGRzGgAN`, sem client_id pré-definido), escopo padrão `openid profile offline_access` e mensagem clara de indisponibilidade quando o CM ID não responde.
- [PR #20 — `--return blob|url` no calendário](https://github.com/centralmacatuba/cli/pull/20): `cm api calendario generate --return url` devolve o JSON `{ano, formato, url}` com a URL pública do arquivo no R2 (só `pdf`/`png`); sem a opção, o padrão `blob` salva o arquivo como antes. O SDK `@centralmacatuba/api` passa a ser fixado na versão exata `0.1.1`.
- [PR #22 — Validação ES256 dos ID Tokens do CM ID](https://github.com/centralmacatuba/cli/pull/22): o CM ID trocou a assinatura dos ID Tokens de EdDSA para ES256; a CLI passa a validar **ES256 via JWKS**, conferindo `id_token_signing_alg_values_supported` do discovery. **Quem usa login CM ID deve atualizar para a 0.1.4** — versões até a 0.1.3 falham ao validar os tokens novos.
- [PR #24 — Migração para `@centralmacatuba/status@0.1.0`](https://github.com/centralmacatuba/cli/pull/24): os comandos `status` e `monitor` passam a ler as fontes públicas pela SDK de status (pin exato `0.1.0`). A saída expõe `stateSince` (desde quando o serviço está no estado atual) e o estado `disabled` para monitores intencionalmente desligados, sem marcá-los como desatualizados; a idade do histórico do Upptime, sozinha, não transforma mais um serviço estável em `unknown`.

- [PR #26 — Modo de depuração `--debug`/`CM_DEBUG`](https://github.com/centralmacatuba/cli/pull/26): `--debug` é alias de `--verbose` e `CM_DEBUG=1` é alias de `CM_VERBOSE=1`; os logs `[cm:debug]` vão sanitizados para **stderr** (stdout e `--json` limpos), sem query, corpo ou credenciais. O `doctor` passa a reportar modo de depuração, perfil ativo e endpoints efetivos. Depuração não é ambiente: não há `CM_ENV` na CLI — para desenvolvimento, use um perfil nomeado próprio.

- [PR #28 — SDK `@centralmacatuba/api@0.1.2` e `--format` no mapa](https://github.com/centralmacatuba/cli/pull/28): o pin do SDK sobe para a versão exata `0.1.2` (contrato OpenAPI 1.2.0, catálogo sincronizado) e `cm api mapa verify --type mapas` passa a aceitar `--format 2d|3d|360`, com rejeição local de `--format` sem `--type mapas` e de valores fora do enum.

## Política de versionamento

O site acompanha a versão publicada identificada acima. Quando houver uma nova linha de versão, cada versão publicada poderá ter uma cópia imutável da documentação em um diretório versionado (por exemplo, `versions/0.1.x/`) e o site manterá uma versão Latest separada.
