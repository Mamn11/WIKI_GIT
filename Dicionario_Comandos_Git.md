# 🧠 Dicionário de Comandos Git

Guia prático e resumido dos comandos mais utilizados no **Git**, com descrições e exemplos de uso.

---

## 📘 1. Configuração Inicial

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git config --global user.name` | Define o nome do usuário. | `git config --global user.name "Mateus Nunes"` |
| `git config --global user.email` | Define o e-mail do usuário. | `git config --global user.email "mateus@email.com"` |
| `git config --list` | Lista as configurações atuais. | `git config --list` |
| `git init` | Inicia um novo repositório Git. | `git init` |
| `git clone` | Clona um repositório remoto. | `git clone https://github.com/usuario/repositorio.git` |

---

## 🔎 2. Estados e Status

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git status` | Mostra o status dos arquivos no repositório. | `git status` |
| `git diff` | Mostra as diferenças entre arquivos modificados. | `git diff` |

---

## 📝 3. Adicionar e Confirmar Alterações

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git add` | Adiciona arquivos para a área de stage. | `git add arquivo.txt` |
| `git add .` | Adiciona todos os arquivos modificados. | `git add .` |
| `git commit -m` | Registra as alterações no histórico. | `git commit -m "mensagem do commit"` |
| `git commit --amend` | Edita o último commit. | `git commit --amend` |

---

## 📜 4. Logs e Histórico

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git log` | Exibe o histórico de commits. | `git log` |
| `git log --oneline` | Mostra commits de forma resumida. | `git log --oneline` |
| `git show` | Mostra detalhes de um commit. | `git show abc1234` |

---

## 🌿 5. Branches (Ramificações)

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git branch` | Lista as branches existentes. | `git branch` |
| `git branch nome` | Cria uma nova branch. | `git branch nova-feature` |
| `git checkout` | Muda para outra branch. | `git checkout main` |
| `git checkout -b` | Cria e muda para nova branch. | `git checkout -b correcoes` |
| `git merge` | Mescla outra branch na atual. | `git merge correcoes` |
| `git branch -d` | Exclui uma branch. | `git branch -d nome-da-branch` |

---

## ☁️ 6. Repositórios Remotos

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git remote add origin` | Adiciona um repositório remoto. | `git remote add origin https://github.com/usuario/repositorio.git` |
| `git remote -v` | Lista os repositórios remotos configurados. | `git remote -v` |
| `git push` | Envia commits locais para o remoto. | `git push origin main` |
| `git push -u origin` | Define a branch padrão para push. | `git push -u origin main` |
| `git pull` | Atualiza o repositório local com mudanças do remoto. | `git pull` |
| `git fetch` | Baixa alterações sem mesclar automaticamente. | `git fetch` |

---

## ♻️ 7. Desfazer Alterações

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git restore` | Restaura arquivos modificados. | `git restore arquivo.txt` |
| `git reset` | Remove arquivos da área de stage. | `git reset arquivo.txt` |
| `git reset --hard` | Descarta todas as mudanças não confirmadas. | `git reset --hard` |
| `git revert` | Cria um commit que desfaz outro commit. | `git revert abc1234` |
| `git clean -fd` | Remove arquivos não rastreados. | `git clean -fd` |

---

## 🏷️ 8. Tags e Versões

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git tag` | Lista todas as tags. | `git tag` |
| `git tag -a` | Cria uma nova tag anotada. | `git tag -a v1.0 -m "Versão 1.0"` |
| `git push origin --tags` | Envia as tags para o repositório remoto. | `git push origin --tags` |

---

## 🤝 9. Colaboração

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git fork` | Cria uma cópia de um repositório no GitHub (via interface). | — |
| `git pull request` | Solicita merge de uma branch (via interface do GitHub). | — |
| `git stash` | Salva temporariamente mudanças não commitadas. | `git stash` |
| `git stash pop` | Restaura mudanças salvas com stash. | `git stash pop` |

---

## ⚙️ 10. Dicas e Utilitários

| **Comando** | **Descrição** | **Exemplo** |
|--------------|----------------|--------------|
| `git alias` | Cria atalhos para comandos frequentes. | `git config --global alias.co checkout` |
| `git blame` | Mostra quem alterou cada linha de um arquivo. | `git blame arquivo.txt` |
| `git shortlog -s -n` | Mostra número de commits por autor. | `git shortlog -s -n` |

---

💡 **Dica:** combine este guia com o `git help <comando>` para explorar opções mais avançadas.

---

📄 _Criado por Mateus Nunes — para uso em estudos e projetos no GitHub._
