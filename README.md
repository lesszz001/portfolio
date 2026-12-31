<div align="center">

<!-- BANNER PRINCIPAL (salve a primeira imagem em assets/banner.jpg) -->
<img src="./assets/banner.jpg" alt="Banner Lesszz - Minecraft Plugin Developer" width="100%" />

<br />

# ✦ Lesszz — Minecraft Plugin Developer ✦

**Desenvolvendo plugins em Java para Paper com foco em mecânicas customizadas, visual estilizado e praticidade dentro do jogo.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Paper_API-26.3-00D2FF?style=for-the-badge&labelColor=0D1117" alt="Paper API" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/Adventure_%26_MiniMessage-3A7BD5?style=for-the-badge&labelColor=0D1117" alt="MiniMessage" />
  <img src="https://img.shields.io/badge/Minecraft-Plugins-62B47A?style=for-the-badge&labelColor=0D1117" alt="Minecraft Plugins" />
</p>

<p>
  <a href="#-sobre-mim">Sobre</a> •
  <a href="#-tecnologias--ferramentas">Stack</a> •
  <a href="#-projeto-em-destaque-lezzedit">LezzEdit</a> •
  <a href="#-roadmap">Roadmap</a> •
  <a href="#-contato">Contato</a>
</p>

</div>

---

## 🧭 Sobre mim

Olá! Eu sou o **Lesszz**, desenvolvedor focado em criação de plugins para servidores **Minecraft (Paper/Bukkit)**.

Gosto de construir ferramentas diretas ao ponto, fáceis de usar por administradores e com acabamento visual caprichado no chat e nos itens — combinando **MiniMessage** (degradês, cores Hex e negrito), **PersistentDataContainer** e **autocompletar inteligente (Tab)**.

- ⚔️ **Foco atual:** plugins utilitários e edição avançada de itens/combate no **Paper 26.3**
- 🧠 **Boas práticas que aplico:** separação de classes por responsabilidade, validação de entradas, permissões (`default: op`) e código limpo
- 🚀 **Em evolução:** expandindo o **LezzEdit** com efeitos especiais em combate e novos sistemas customizados

---

## 🛠️ Tecnologias & Ferramentas

<div align="center">

| Área | Ferramentas & Bibliotecas |
| :---: | :--- |
| **Linguagem & Build** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Minecraft APIs** | ![Paper API](https://img.shields.io/badge/Paper_API-26.3-00D2FF?style=flat-square&labelColor=0D1117) ![Adventure](https://img.shields.io/badge/Adventure_%2F_MiniMessage-3A7BD5?style=flat-square&labelColor=0D1117) ![PDC](https://img.shields.io/badge/PersistentDataContainer-NBT_Seguro-5865F2?style=flat-square&labelColor=0D1117) |
| **Ambiente & Versionamento** | ![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) |

</div>

---

## ⚔️ Projeto em Destaque: LezzEdit

<table>
  <tr>
    <td width="220" align="center">
      <!-- EMBLEMA DO PROJETO (salve a segunda imagem em assets/lezzedit-icon.png) -->
      <img src="./assets/lezzedit-icon.png" alt="Emblema LezzEdit" width="180" />
    </td>
    <td>
      <h3>✦ ʟᴇᴢᴢᴇᴅɪᴛ — Editor Avançado de Itens</h3>
      <p>
        Plugin em <strong>Java (Paper 26.3)</strong> feito para administradores criarem e personalizarem armas e itens especiais direto no jogo, sem conflitar com comandos clássicos como <code>/item</code>.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Status-Ativo-38EF7D?style=flat-square&labelColor=0D1117" alt="Status Ativo" />
        <img src="https://img.shields.io/badge/Versão-1.0--SNAPSHOT-00D2FF?style=flat-square&labelColor=0D1117" alt="Versão" />
        <img src="https://img.shields.io/badge/Permissão-lezzedit.admin-FFB347?style=flat-square&labelColor=0D1117" alt="Permissão" />
      </p>
      <p>
        <a href="https://github.com/SEU-USUARIO/LezzEdit">
          <img src="https://img.shields.io/badge/Ver_Repositório-LezzEdit-00D2FF?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="Repositório LezzEdit" />
        </a>
      </p>
    </td>
  </tr>
</table>

### ✨ Principais Recursos

- 🏷️ **Nome e cor separados ou combinados** — defina o nome e aplique códigos `&` (ex.: `&c`, `&4&l`, `&b&l`) depois ou direto no texto, sempre sem itálico indesejado.
- 📜 **Descrição (Lore) linha por linha** — adicione, edite por número, remova ou limpe linhas com cores personalizadas e suporte a linha em branco (`&r`).
- 💥 **Força extra invisível** — aplica bônus de dano persistente no item via `PersistentDataContainer` (`NamespacedKey`), somado automaticamente em `EntityDamageByEntityEvent`.
- 🔮 **Encantamentos sem travas (nível 1–255)** — nomes em **português** (com ou sem acento), ignorando limites padrão e conflitos (ex.: Afiação + Julgamento na mesma espada).
- ⌨️ **Autocompletar inteligente (Tab)** — sugere comandos, cores, encantamentos em português, apenas os encantamentos **já presentes no item** ao remover e apenas as **linhas existentes** ao editar a descrição.
- 🎨 **Painel do Operador estilizado** — exibe no chat um painel limpo em degradê MiniMessage com assinatura `Desenvolvedor: Lesszz` sempre que um OP (ou jogador com `lezzedit.admin`) entra no servidor.
- 🛡️ **Proteções integradas** — valida console, mão vazia, entradas não numéricas (`try/catch`), índices de linha e limites de nível antes de alterar qualquer item.

<details>
<summary><strong>📋 Clique para ver todos os comandos do /lezzedit</strong></summary>

<br />

| Comando | Função | Exemplo |
| :--- | :--- | :--- |
| `/lezzedit nome <texto>` | Altera o nome do item na mão (aceita `&` no meio) | `/lezzedit nome &c&lEspada de &6&lFogo` |
| `/lezzedit <&código>` | Pinta o nome atual do item preservando o texto | `/lezzedit &4&l` |
| `/lezzedit forca <número>` | Grava dano extra invisível via PDC | `/lezzedit forca 10.5` |
| `/lezzedit desc add <texto>` | Adiciona nova linha na descrição (`&r` pula linha) | `/lezzedit desc add &4&l✦ &c&lLÂMINA INFERNAL` |
| `/lezzedit desc set <linha> <texto>` | Substitui uma linha específica da descrição | `/lezzedit desc set 1 &e&lRelíquia Antiga` |
| `/lezzedit desc remover <linha>` | Apaga apenas a linha informada | `/lezzedit desc remover 2` |
| `/lezzedit desc limpar` | Remove toda a descrição do item | `/lezzedit desc limpar` |
| `/lezzedit encantar add <enc> <nível>` | Aplica encantamento em PT-BR (1–255, sem conflitos) | `/lezzedit encantar add afiacao 7` |
| `/lezzedit encantar remover <enc>` | Remove um encantamento específico do item | `/lezzedit encantar remover afiacao` |
| `/lezzedit encantar limpar` | Remove todos os encantamentos do item | `/lezzedit encantar limpar` |

</details>

<details>
<summary><strong>🧩 Arquitetura do Código (br.org.lesszz.lezzEdit)</strong></summary>

<br />

| Arquivo | Responsabilidade |
| :--- | :--- |
| `LezzEdit.java` | Classe principal: inicializa `NamespacedKey`, registra comando, TabCompleter, ouvintes e fornece o helper `formatar(...)` (MiniMessage). |
| `ItemCommand.java` | Executor de `/lezzedit` com mensagens estilizadas (`PREFIXO_ERRO`, `PREFIXO_AVISO`, `PREFIXO_OK`) e validações completas. |
| `EncantamentosUtil.java` | Dicionário (`LinkedHashMap`) que mapeia nomes em português aos encantamentos oficiais e normaliza acentos/maiúsculas. |
| `LezzEditTabCompleter.java` | Gera e filtra sugestões dinâmicas no Tab para todos os subcomandos, níveis, linhas e encantamentos. |
| `CombateListener.java` | Escuta `EntityDamageByEntityEvent` e aplica o bônus salvo no `PersistentDataContainer` da arma. |
| `JoinListener.java` | Exibe o painel de boas-vindas e comandos rápidos no chat para OPs e jogadores com `lezzedit.admin`. |

</details>

---

## 📦 Outros Projetos & Aprendizado

| Projeto | Descrição | Tech |
| :--- | :--- | :---: |
| **BoasVindas** | Primeiro plugin de estudo em Paper focado em eventos de entrada (`PlayerJoinEvent`). | `Java` • `Paper` |
| *Próximo projeto...* | *Espaço reservado para o próximo plugin em desenvolvimento.* | `Em breve` |

---

## 📸 Screenshots em Jogo

> **Dica:** adicione prints da sua Espada de Fogo e do Painel do Operador dentro da pasta `assets/` e descomente as linhas abaixo!

<!--
<div align="center">
  <img src="./assets/espada-preview.png" alt="Preview da arma personalizada no LezzEdit" width="48%" />
  <img src="./assets/painel-op.png" alt="Painel do Operador ao entrar no servidor" width="48%" />
</div>
-->

---

## 🗺️ Roadmap

- [x] Sistema de nome e códigos de cor (`&`) independentes
- [x] Dano extra persistente com `PersistentDataContainer`
- [x] Descrição (Lore) linha por linha (`add`, `set`, `remover`, `limpar`)
- [x] Mensagens e Painel do Operador estilizados com **MiniMessage**
- [x] Encantamentos em português sem travas (1–255) + `TabCompleter` inteligente
- [ ] Inserção de linha no meio da descrição (`/lezzedit desc inserir`)
- [ ] Efeitos de poção / fogo ao atacar com armas customizadas
- [ ] Novos plugins para servidores Minecraft

---

## 📬 Contato

<div align="center">

Quer trocar uma ideia, reportar algo ou colaborar em um projeto de Minecraft?

<p>
  <a href="https://github.com/SEU-USUARIO">
    <img src="https://img.shields.io/badge/GitHub-SEU--USUARIO-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="mailto:SEU-EMAIL@exemplo.com">
    <img src="https://img.shields.io/badge/Email-Contato-00D2FF?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D1117" alt="Email" />
  </a>
  <a href="https://discord.com">
    <img src="https://img.shields.io/badge/Discord-SEU_DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
</p>

<br />

<img src="https://img.shields.io/badge/Desenvolvedor-Lesszz-00D2FF?style=for-the-badge&labelColor=0D1117" alt="Desenvolvedor Lesszz" />

<sub>Feito com ☕, blocos de obsidiana e Java • Paper API 26.3</sub>

</div>
