# Status de Evolução e Publicação — `search_app_bar_page` (Flutter `3.50` / `material_ui` / GetX)

> **Data do snapshot:** `2026-12-23`
> **Checkpoint de 30 dias (gatilho Plano B):** `2027-01-22`
> **Ambiente validado:** `Flutter 3.50.4` (stable) | `Dart 3.14.4` | Web (Chrome)

---

## 1. Estado Atual das Branches

| Branch | Commit HEAD | Versão | `get` | `material_ui` | Publicável no `pub.dev`? |
|---|---|---|---|---|---|
| `master` (`origin/master`) | `a545f05` | `4.4.4` | `^4.7.3` (hosted) | Não (`flutter/material.dart`) | Sim (linha estável atual) |
| `lab/flutter-3.50-getx5` (`origin/lab/flutter-3.50-getx5`) | `51ad84b` | `5.1.4-rc.1` | `git:` fixado em `a294d2fbfc65856ca1da1bd37e5018e778e8939a` | Sim (`^1.14.0` direta, 28 imports migrados) | **Não** (`publish_to: "none"` + `get` via `git:`) |

### Evidência do Laboratório (`lab/flutter-3.50-getx5`)
- **Erro encontrado antes da migração:** `No MaterialLocalizations found.` em `example/lib/main.dart:63` porque `getx-a294d2/lib/get_navigation/src/root/get_material_app.dart:2` importa `package:material_ui/material_ui.dart`, enquanto `lib/` e `example/lib/` ainda importavam `package:flutter/material.dart`.
- **Correção validada:** `material_ui: ^1.14.0` adicionada em `pubspec.yaml` e `example/pubspec.yaml`, **28 imports** migrados (`26` em `lib/`, `2` em `example/lib/`), `WillPopScope` → `PopScope` (`onPopInvokedWithResult`) em `example/lib/main.dart:693`.
- **Resultado:** `flutter pub get` (raiz e `example/`) exit code `0`; `example/` compilou e rodou no Chrome sem erros (confirmado pelo operador).

---

## 2. Pontos de Bloqueio para Publicar no `pub.dev`

O **`get` é o único bloqueador externo** do `search_app_bar_page`:

- `diacritic` e `meta` são Dart puro (não dependem de `flutter/material.dart` nem de `material_ui`).
- `get: ^4.7.3` está há **13 meses** sem atualização no `pub.dev`.
- `get: 5.0.0-release-candidate-9.3.3` está há **6 meses** sem atualização no `pub.dev`.
- O fix para Flutter `3.50` / `material_ui` ([jonataslaw/getx#3494](https://github.com/jonataslaw/getx/issues/3494) / PR `#3472`) está na `master` do GetX (`a294d2`, `2026-10-31`), mas **não foi publicado**.
- O `pub.dev` rejeita pacotes com dependência `git:` (`invalid_dependency`).

### Ajustes internos pendentes na hora de publicar (não bloqueiam hoje)
- Remover `publish_to: "none"` de `pubspec.yaml`.
- Atualizar `environment` para refletir o requisito real de `material_ui` (ex.: `flutter: ">=3.47.0"` e `sdk: ">=3.13.0 <4.0.0"`), evitando quebra em usuários de Flutter antigo.
- Garantir compatibilidade de `example/pubspec.yaml` com a versão publicada do `get`.
- Decidir destino do aviso `unreachable_from_main` em `SimpleAppBarPage` (`example/lib/main.dart:519`).

---

## 3. O Que Fazer **Quando o GetX Atualizar** no `pub.dev`

1. Confirmar no `pub.dev` que a nova versão publicada do `get` inclui o PR `#3472` (`material_ui`).
2. Na branch `lab/flutter-3.50-getx5` (ou nova branch de release da trilha v5):
   - Trocar a dependência `git:` do `get` pela versão publicada no `pub.dev` (em `pubspec.yaml` e `example/pubspec.yaml`).
   - Remover `publish_to: "none"` de `pubspec.yaml`.
   - Subir `environment` (`sdk` / `flutter`) conforme o requisito real de `material_ui` e da nova versão do `get`.
   - Atualizar `CHANGELOG.md` e definir a versão final de pré-release/release (ex.: `5.1.4-rc.1` se GetX ainda for RC, ou major/minor estável quando GetX 5 for estável).
3. Validar:
   - `flutter pub get` (raiz e `example/`).
   - `flutter analyze` e execução do `example/` (Web e/ou Android).
   - `dart pub publish --dry-run` (precisa passar sem `invalid_dependency`).
4. Publicar no `pub.dev` e manter `master` (`4.4.4`) apenas enquanto a trilha GetX 4.x ainda tiver consumidores.

---

## 4. Plano B — Se em 30 Dias (`2027-01-22`) o GetX Não Atualizar

Checar novamente o `pub.dev` e a issue [jonataslaw/getx#3494](https://github.com/jonataslaw/getx/issues/3494) em **`2027-01-22`**. Se não houver release publicada, seguir esta matriz de decisão:

| Cenário | Ação | Impacto no `pub.dev` | Impacto nos seus apps (ex.: `to_de_plantao`) |
|---|---|---|---|
| **A — Consumo interno / privado (recomendado como primeiro passo)** | Manter `search_app_bar_page` na branch `lab/flutter-3.50-getx5` (`51ad84b`), consumido via `git:` ou `path:`. | Não publica no `pub.dev` (fica com `publish_to: "none"`). | Exige que o app consumidor aponte `get` para o **mesmo commit `a294d2`** (ou fork próprio). |
| **B — Fork próprio do GetX (plano de contingência real)** | Criar fork mantido por você (`MarceloRab/getx` ou similar) a partir de `a294d2` (fixando commit SHA, nunca branch móvel) e apontar `search_app_bar_page` (branch `lab`) e os apps para o fork. | Não publica no `pub.dev` enquanto usar `git:`. | Desacopla totalmente do abandono do autor do GetX; permite corrigir compatibilidade com futuros Flutter SDKs. |
| **C — Publicar fork no `pub.dev` (somente se necessário)** | Publicar um pacote com nome próprio (ex.: `get_...`) ou migrar para alternativa mantida caso a comunidade consolide um sucessor. | Exige manutenção pública contínua (evitar salvo necessidade real). | Alto custo de manutenção; só vale se `A`/`B` deixarem de bastar. |

### Regra de Ouro para o Plano B
- **Nunca** misturar `package:flutter/material.dart` e `package:material_ui/material_ui.dart` na mesma árvore de widgets.
- **Sempre** fixar **commit SHA explícito** em qualquer dependência `git:`.
- No `to_de_plantao`, lembre-se de que existem bloqueios adicionais além do `get` (`calendar_view 2.0.0`, `bot_toast 4.1.3`, `responsive_framework 1.5.1` e salto GetX v4 → v5) — ver relatório completo em `C:\Users\Rabelo\projects\to_de_plantao\migracao_update\PLANO_B_GETX_MATERIAL_UI_LAB.md`.
