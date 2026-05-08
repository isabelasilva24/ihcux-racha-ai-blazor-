
# ihcux-racha-ai-blazor

Projeto desenvolvido para a disciplina de Interação Humano Computador e UX utilizando Blazor (.NET).

---

# Objetivo

Criar um dashboard financeiro do aplicativo fictício “RachaAí”, aplicando conceitos de:

- Hierarquia Visual
- Componentização
- UX/UI
- Responsividade
- Heurísticas de Nielsen
- Bootstrap no Blazor

---

# Funcionalidades

✅ Dashboard financeiro  
✅ Cards de resumo financeiro  
✅ Lista de grupos ativos  
✅ Busca de grupos em tempo real  
✅ Interface responsiva  
✅ Sidebar de navegação  
✅ Indicadores visuais com cores  
✅ Tratamento de lista vazia  

---

# Estrutura do Projeto

```text
Models/
 └── Grupo.cs

Pages/
 └── Dashboard.razor

Shared/
 └── GrupoCard.razor
````

---

# Implementação Blazor

A hierarquia visual criada no wireframe foi transformada em componentes Blazor utilizando Bootstrap para organização e responsividade.

Os cards superiores destacam rapidamente as informações financeiras do usuário, seguindo a heurística de “Visibilidade do Status do Sistema”.

As cores verde e vermelha ajudam o usuário a identificar valores positivos e negativos rapidamente.

---

# Dificuldade Técnica

O maior desafio foi organizar os componentes e estilizar a interface para ficar semelhante ao protótipo visual criado no Miro.

Também foi necessário trabalhar com:

* listas dinâmicas
* filtros em tempo real
* componentização
* estilização personalizada no Blazor

---

# Como executar o projeto

No terminal execute:

```bash
dotnet run
```

Após iniciar o servidor, acessar obrigatoriamente:

```text
http://localhost:5192/dashboard
```

---

# Tecnologias Utilizadas

* C#
* .NET
* Blazor
* Bootstrap
* HTML
* CSS

```
```
