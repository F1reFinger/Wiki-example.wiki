# 📚 Guia de Padrões: Como Criar e Manter a Wiki do Projeto

Este documento define a estrutura e o passo a passo para a criação de uma Wiki técnica voltada a projetos que envolvem software, integração com hardware, configurações de sistema e arquitetura.

---

## 🎯 1. Estrutura Padrão de Páginas

Para garantir a consistência, a Wiki de qualquer projeto deste nível deve ser dividida nas seguintes páginas principais:

| Página | Objetivo | O que deve conter |
| :--- | :--- | :--- |
| **`Home.md`** | Visão geral do projeto. | Resumo do objetivo, tecnologias utilizadas e índice de navegação. |
| **`Arquitetura.md`** | Estrutura técnica do sistema. | Diagramas de blocos, comunicação entre módulos e papéis dos componentes. |
| **`Configuração-e-Hardware.md`** | Preparação do ambiente e periféricos. | Instalação de dependências, regras de sistema, permissões de portas e acessos. |
| **`Compilacao-e-Execucao.md`** | Guia prático de inicialização. | Passos de build, limpeza de arquivos residuais, variáveis de ambiente e execução. |
| **`Problemas-Conhecidos.md`** | Base de conhecimento e *troubleshooting*. | Erros comuns, limitações do framework, pegadinhas de código e soluções rápidas. |

---

## 🛠️ 2. Diretrizes de Formatação de Conteúdo

Para manter o material de fácil leitura para a equipe:

* **Validação Imediata:** Sempre que indicar um comando de configuração, inclua em seguida o comando para checar se deu certo.
* **Alertas de Risco:** Destaque passos que exigem reinicialização do sistema ou que podem afetar o funcionamento de periféricos utilizando caixas de citação (`>`).
* **Blocos de Código Completos:** Não coloque apenas trechos isolados de comandos; forneça o bloco pronto para cópia com comentários explicativos.

---

## ✍️ 3. Modelo para Registro de Problemas Técnicos

Quando encontrar uma limitação no código ou um erro recorrente de configuração, documente-o na página de **Problemas Conhecidos** usando este padrão:

`` `markdown
### [Título Claro do Problema]

* **Sintoma:** O que acontece no sistema quando esse erro ocorre?
* **Causa Raiz:** Por que o framework, linguagem ou sistema se comporta dessa forma?
* **Solução:**
  ```bash
  # Comando ou trecho de código que resolve a situação