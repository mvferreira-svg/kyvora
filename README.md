# kyvora
Dashboard gerencial (dashboard-gestao.html) do sistema Visual Tec em HTML5, Bootstrap 5.0.2, CSS externo e JS externo modular.

# Visual Tec — Dashboard de Gestão

Tela inicial de gestão (`dashboard-gestao.html`) desenvolvida com **Bootstrap 5.0.2**, **CSS externo** (`css/style.css`) baseado em variáveis `:root` e **JavaScript externo** (`js/script.js`).

## Estrutura
- `dashboard-gestao.html`: Navbar padrão, cabeçalho com filtro de período, grid responsivo com 4 cards de KPI e 2 áreas reservadas para gráficos (`#graficoReceitaContainer` e `#graficoStatusContainer`).
- `css/style.css`: Identidade visual do sistema via variáveis CSS `:root` e ajustes sobre o grid do Bootstrap 5.0.2.
- `js/script.js`: Atualização dos indicadores por período (`7d`, `30d`, `90d`), ação do botão de atualizar e disparo do evento `visualtec:periodChange` para integração com bibliotecas de gráficos.
