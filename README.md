# 🛡️ Análise de Integridade e Vetores de Ataque no FiveM (GTA Roleplay)

### 📂 Parte 1: Análise Forense de Integridade em Arquivos RAGE (.rpf)
  
---

![Status](https://img.shields.io/badge/Status-Completed-green)
![Domain](https://img.shields.io/badge/Domain-Reverse_Engineering_%26_Forensics-blue)
![Target](https://img.shields.io/badge/Target-RAGE_Package_Files-orange)

---

### 🎯 Objetivo 
Essa parte da análise foca na engenharia reversa e análise estrutural de arquivos **RAGE Package Files (.rpf)** utilizados no *modding* do FiveM. O objetivo é diferenciar modificações cosméticas legítimas de *exploits* que alteram a física do jogo, frequentemente camuflados como *"otimizações de FPS"*.

---

## 🔍 Fundamentação Técnica: O Mecanismo de Override

O motor do GTA V utiliza um sistema de carregamento em "Cascata".
1.  O jogo carrega os arquivos base (`common.rpf`, `update.rpf`).
2.  O cliente FiveM verifica o diretório `AppData\Local\FiveM\FiveM.app\mods`.
3.  **A Vulnerabilidade:** Se um arquivo na pasta `mods` replicar a estrutura interna de pastas do jogo (ex: `content/data/`), o motor prioriza o arquivo modificado, sobrescrevendo a regra original sem validação de integridade (em servidores sem *Pure Mode*).

---

## 🕵️‍♂️ Estudo de Caso: Análise Comparativa de Amostras

Foram analisadas três categorias de arquivos extraídos de comunidades de *cheating*, revelando uma clara distinção estrutural.

### 1. Amostra Benigna (Visual)
* **Arquivo:** `Attachs de arma roxo.rpf`
* **Vetor:** Substituição de Textura (Skin).
* **Estrutura Interna:**
    * Contém apenas arquivos `.ydr` (Modelos 3D) e `.ytd` (Dicionários de Textura).
    * Ausência de arquivos de metadados ou configuração.
* **Veredito:** Altera apenas a renderização local da arma, sem impacto mecânico.

### 2. Amostra Maliciosa (Physics Exploit disfarçado de "Otimização")
* **Arquivos:** `otimizacao.rpf`
* **Disfarce:** Engenharia social vendendo o arquivo como "Melhoria de FPS".
* **Análise Forense:** A extração revelou arquivos `.meta` que controlam a física balística.

| Arquivo Identificado | Função no Motor RAGE | Modificação no Exploit |
| :--- | :--- | :--- |
| **`daccuracy.meta`** | Tabela de precisão de armas. | Valores de `Spread` zerados (No-Recoil / No-Spread). |
| **`weaponanimations.meta`** | Duração de animações. | Frames de recarga reduzidos drasticamente (Fast-Reload). |
| **`weaponcomponents.meta`** | Status de acessórios. | Aumento de dano e alcance em silenciadores/pentes. |
| **`playerinfo.ymt`** | Atributos do personagem. | Regeneração de saúde e estamina acelerada. |

### 3. Amostra Maliciosa Específica (Aimbot)
* **Arquivo:** `aimbot.rpf`
* **Vetor:** Exploração do "Lock-on" nativo para controle.
* **Análise Forense:**
    * **Arquivo Crítico:** `playertargetting.ymt` (Localizado em `data/tune`).
    * **A Exploração:** Este arquivo controla a assistência de mira para controles. O exploit maximiza os valores de `LockOnRange` e `LockOnSpeed` e remove o `TimeBeforeLock`.
    * **Resultado:** Cria um efeito de "Soft Aimbot" que puxa a mira para o alvo instantaneamente, funcionando inclusive para usuários de mouse/teclado se o jogo for enganado a pensar que um controle está conectado.

---

## 🧬 Anatomia do Pacote Malicioso

Ao contrário de mods visuais que contêm imagens e modelos, um `.rpf` de trapaça é composto quase inteiramente por **texto de configuração (XML/Meta)**.

A estrutura de diretórios padrão encontrada na engenharia reversa foi:

```
[Raiz do Exploit .rpf]
├── assembly.xml           (Metadados do instalador - Ignorado pelo jogo na carga direta)
├── content.xml            (Tabela de alocação de recursos)
└── content/
    └── data/              (A pasta crítica de Override)
        ├── playertargetting.ymt    <-- Aimbot / Lock-on
        ├── daccuracy.meta          <-- No-Recoil
        ├── visualsettings.dat      <-- Remoção de Chuva/Neblina/Sombras (No-Night)
        ├── materials.meta          <-- Penetração de Balas (Wallbang)
        └── handling.meta           <-- Aceleração de Veículos (Volante leve)
```
---

## 🔒 Mitigação dos Exploits .RPF

A defesa mais eficaz contra *exploits* de física, arquivos `aimbot.rpf` e `otimizacao.rpf`) é impedir que o cliente carregue os arquivos modificados.

### Implementação do Pure Mode (`sv_pureLevel`)
O FiveM possui uma proteção nativa que valida assinaturas digitais dos arquivos do jogo.

**Configuração no `server.cfg`:**

```
set sv_pureLevel 1
# Nível 1: Bloqueia arquivos de dados (.meta, .xml), mas permite gráficos/áudio.
# Recomendado para servidores de RP casuais que permitem skins de terceiros.


set sv_pureLevel 2
# Nível 2: Bloqueio Total (Whitelist restrita).
# Bloqueia qualquer arquivo modificado. Obrigatório para servidores PvP/Competitivos.
```
---

