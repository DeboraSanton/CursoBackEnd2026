# Testes de Validação Técnica — Maintenance Flow

## 1. Sobre os testes

Esta etapa teve como objetivo verificar o funcionamento das principais funcionalidades do sistema **Maintenance Flow**, desenvolvido com Laravel. Foram realizados oito testes de validação técnica para conferir a renderização das páginas, a organização dos componentes, o funcionamento das estruturas Blade e a segurança na exibição das informações.

## 2. Testes realizados

### Teste 1 — Renderização do Dashboard

**Objetivo:** Verificar se a página inicial do sistema é carregada corretamente e redireciona para o Dashboard.

**Procedimento:** Acessar `http://localhost:8000/` e verificar o redirecionamento para `/dashboard`.

**Resultado:** O Dashboard foi carregado corretamente, apresentando os quatro cards de indicadores (KPIs), com suas respectivas informações e cores.

**Evidência:**

![alt text](image.png)

---

### Teste 2 — Layout Mestre Compartilhado

**Objetivo:** Verificar se as páginas do sistema utilizam o mesmo layout principal.

**Procedimento:** Navegar entre as páginas Dashboard, Equipamentos e Ordens de Serviço.

**Resultado:** Foi possível verificar a padronização da barra superior, do rodapé e dos demais elementos visuais. O menu também destaca a página atual por meio da classe `ativo`.

**Evidência:**

![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

---

### Teste 3 — Loop de Equipamentos

**Objetivo:** Validar o funcionamento do loop `@forelse` e da variável especial `$loop` do Blade.

**Procedimento:** Acessar a página de Equipamentos e observar a apresentação dos registros.

**Resultado:** Os registros são apresentados com cores alternadas nas linhas da tabela. O primeiro equipamento recebe a identificação `[Top 1]`, utilizando as propriedades `$loop->even` e `$loop->first`.

**Evidência:**

![alt text](image-5.png)

---

### Teste 4 — Tratamento de Lista Vazia

**Objetivo:** Verificar o comportamento do sistema quando nenhum registro corresponde aos filtros selecionados.

**Procedimento:** Acessar a rota `/ordens?status=inexistente`.

**Resultado:** O sistema apresentou a mensagem informando que nenhuma ordem de serviço foi localizada com os critérios selecionados, evitando que a tabela fique sem uma indicação para o usuário.

**Evidência:**

![alt text](image-4.png)

---

### Teste 5 — Proteção contra XSS

**Objetivo:** Verificar a proteção contra ataques de Cross-Site Scripting (XSS) na exibição dos dados.

**Procedimento:** Cadastrar uma ordem de serviço utilizando como título o seguinte conteúdo:

`<script>alert('Ataque XSS!');</script>`

Em seguida, acessar a listagem de Ordens de Serviço.

**Resultado:** O conteúdo foi exibido como texto, sem executar o código JavaScript. Isso ocorre porque o Blade utiliza a sintaxe `{{ }}`, que realiza o escape dos dados exibidos na página.

**Evidência:**

[alt text](image-6.png)
---

### Teste 6 — Inspeção das Views Compiladas

**Objetivo:** Verificar a compilação dos arquivos Blade pelo Laravel.

Procedimento: Acessar a pasta storage/framework/views e inspecionar os arquivos PHP gerados pelo framework.

Resultado: Foram encontrados arquivos PHP compilados contendo chamadas como echo e(...), demonstrando a conversão das expressões Blade em código PHP e o tratamento de escape das informações.

**Evidência:**
![alt text](image-7.png)
---


### Teste 7 — Limpeza das Views Compiladas

**Objetivo:** Verificar o funcionamento do comando responsável por limpar os arquivos de views compiladas.

**Procedimento:** Executar o comando:

`php artisan view:clear`

Depois, acessar novamente uma página do sistema e verificar a geração dos arquivos compilados.

**Resultado:** O comando realizou a limpeza das views compiladas. Após acessar novamente as páginas, o Laravel gerou os arquivos necessários para a renderização.

**Evidência:**
![alt text](image-8.png)
![alt text](image-9.png)
---


### Teste 8 — Funcionamento de @push e @stack

**Objetivo:** Verificar a utilização das diretivas @push e @stack para organizar a inclusão de scripts nas páginas.

**Procedimento:** Acessar os detalhes de uma ordem de serviço por meio do botão **Ver Ficha** e inspecionar a estrutura da página utilizando as ferramentas de desenvolvedor do navegador (F12).

**Resultado:** Foi possível verificar a inclusão do script da página no local definido pela diretiva @stack('scripts'), presente no layout principal, permitindo organizar os scripts específicos de cada página.

**Evidência:**
![alt text](image-10.png)
---

