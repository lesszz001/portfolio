<div align="center">

<pre>
██╗     ███████╗███████╗███████╗███████╗███████╗
██║     ██╔════╝██╔════╝██╔════╝╚══███╔╝╚══███╔╝
██║     █████╗  ███████╗███████╗  ███╔╝   ███╔╝ 
██║     ██╔══╝  ╚════██║╚════██║ ███╔╝   ███╔╝  
███████╗███████╗███████║███████║███████╗███████╗
╚══════╝╚══════╝╚══════╝╚══════╝╚══════╝╚══════╝
</pre>

<h1>✦ Lesszz — Minecraft Plugin Developer ✦</h1>

<p><strong>Desenvolvimento de plugins em Java para servidores Paper, com foco em mecânicas customizadas, organização e boa experiência dentro do jogo.</strong></p>

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Paper_API-26.3-00D2FF?style=for-the-badge&labelColor=0D1117" alt="Paper API" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/MiniMessage-3A7BD5?style=for-the-badge&labelColor=0D1117" alt="MiniMessage" />
  <img src="https://img.shields.io/badge/Minecraft-Plugins-62B47A?style=for-the-badge&labelColor=0D1117" alt="Minecraft Plugins" />
</p>

<p>
  <a href="#-sobre-mim">Sobre</a> •
  <a href="#-tecnologias-e-ferramentas">Stack</a> •
  <a href="#-o-que-eu-desenvolvo">Especialidades</a> •
  <a href="#-projetos">Projetos</a> •
  <a href="#-contato">Contato</a>
</p>

</div>

---

## 🧭 Sobre mim

Olá! Eu sou o **Lesszz**, desenvolvedor focado na criação de plugins para servidores **Minecraft (Paper/Bukkit)** em **Java**.

Busco construir sistemas práticos para administradores e jogadores, juntando código organizado com um visual bem acabado dentro do jogo — desde comandos intuitivos com sugestões automáticas até mensagens estilizadas e dados persistentes nos itens.

```yaml
# perfil.yml
desenvolvedor: "Lesszz"
foco: "Plugins Minecraft (Paper / Java)"
estilo: "Código limpo, interfaces claras no chat e sistemas customizados"
status: "Construindo novos projetos e evoluindo na prática"
```

---

## 💻 Tecnologias e Ferramentas

<div align="center">

| Área | Ferramentas & Bibliotecas |
| :---: | :--- |
| **Linguagem & Build** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat-square&logo=yaml&logoColor=white) |
| **Minecraft APIs** | ![Paper API](https://img.shields.io/badge/Paper_API-26.3-00D2FF?style=flat-square&labelColor=0D1117) ![Adventure](https://img.shields.io/badge/Adventure_%2F_MiniMessage-3A7BD5?style=flat-square&labelColor=0D1117) ![PDC](https://img.shields.io/badge/PersistentDataContainer-Dados_no_Item-5865F2?style=flat-square&labelColor=0D1117) |
| **Ambiente & Fluxo** | ![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) |

</div>

---

## ⚡ O que eu desenvolvo

- **Comandos & Autocompletar (`TabCompleter`)** — comandos organizados com subcomandos, sugestões dinâmicas enquanto o jogador digita e validações contra entradas inválidas.
- **Interface no Chat (`Adventure / MiniMessage`)** — mensagens limpas com degradês, cores Hex, prefixos consistentes e painéis de ajuda voltados para operadores (`OP`).
- **Customização de Itens & Combate** — manipulação de `ItemMeta` (nomes, cores, descrições linha por linha e encantamentos) além de eventos de combate (`Listener`).
- **Dados Persistentes (`PersistentDataContainer`)** — gravação de atributos customizados diretamente nos itens por meio de `NamespacedKey`, sem depender de bancos externos quando não é necessário.
- **Organização em Camadas** — separação do plugin por responsabilidade (classe principal, comandos, utilitários, sugestões e ouvintes de eventos) e controle de permissões no `plugin.yml`.

<details>
<summary><strong>🧱 Como organizo um plugin (clique para expandir)</strong></summary>

<br />

```text
src/main/
├── java/br/org/lesszz/<projeto>/
│   ├── ClassePrincipal.java    # Inicialização, registro de comandos e eventos
│   ├── Comandos.java           # Lógica de execução e validação das entradas
│   ├── TabCompleter.java       # Sugestões inteligentes no chat
│   ├── Listeners.java          # Reações aos eventos do servidor
│   └── Utils.java              # Funções auxiliares e mapeamentos
└── resources/
    └── plugin.yml              # Metadados, comandos e permissões
```

</details>

---

## 📦 Projetos

> Esta seção será atualizada conforme cada repositório oficial for publicado no GitHub.

<table>
  <tr>
    <th>Projeto</th>
    <th>Descrição</th>
    <th>Stack</th>
    <th>Link</th>
  </tr>
  <tr>
    <td><strong>🚧 Em breve</strong></td>
    <td>Primeiro plugin oficial em fase de publicação (repositório e documentação dedicada em preparo).</td>
    <td><code>Java</code> • <code>Paper</code></td>
    <td><em>Em breve</em></td>
  </tr>
  <tr>
    <td><strong>💡 Próximo projeto</strong></td>
    <td>Espaço reservado para futuros plugins e experimentos para servidores Minecraft.</td>
    <td><code>Java</code> • <code>Paper</code></td>
    <td><em>Planejado</em></td>
  </tr>
</table>

---

## 🗺️ Foco Atual & Próximos Passos

- [x] Estruturação de plugins Paper com Maven e IntelliJ IDEA
- [x] Comandos customizados, permissões (`plugin.yml`) e `TabCompleter` dinâmico
- [x] Estilização avançada de mensagens e itens com MiniMessage
- [x] Uso de `PersistentDataContainer` e ouvintes de eventos
- [ ] Publicação dos primeiros repositórios oficiais com documentação própria
- [ ] Trabalhar com arquivos de configuração (`config.yml`) editáveis pelo dono do servidor
- [ ] Criar sistemas mais avançados de combate, efeitos e menus em inventário (GUI)

---

## 📬 Contato

<div align="center">

Quer trocar uma ideia, acompanhar os próximos plugins ou falar sobre um projeto de Minecraft?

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

<sub>Feito com Java, blocos e café • Paper API</sub>

</div>
