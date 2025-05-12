# Plano de Redesign do Site Casas Brilar

## 1. Visão Geral e Objetivos

O objetivo principal é modernizar o site da Casas Brilar, tornando-o mais atraente visualmente, responsivo para dispositivos móveis, fácil de navegar e com informações atualizadas. O novo site será estático (HTML, CSS, JavaScript), o que garante bom desempenho e segurança, e será hospedado no GitHub Pages, conforme solicitado.

Manteremos o conteúdo informativo existente, o logo da empresa e os links importantes como a Loja Virtual.

## 2. Tecnologia Proposta

*   **Estrutura:** HTML5 semântico.
*   **Estilização:** CSS3, utilizando um framework responsivo como Bootstrap 5 ou Tailwind CSS para garantir um design moderno e adaptável a todas as telas.
*   **Interatividade:** JavaScript (ES6+) para pequenas interações e funcionalidades, como o menu mobile e validações de formulário (se necessário, complementando o serviço de formulário).
*   **Formulário de Contato:** Integração com um serviço de backend como Formspree.io. Isso permitirá que os envios do formulário de contato sejam encaminhados para o e-mail da Casas Brilar sem a necessidade de um servidor de backend próprio.
*   **Hospedagem:** GitHub Pages (gratuito para repositórios públicos).

## 3. Estrutura do Site e Conteúdo das Páginas

O site manterá as seguintes páginas principais, com conteúdo revisado e layout modernizado:

*   **Página Inicial (Home):
    *   **Layout:** Limpo, com boa hierarquia visual.
    *   **Conteúdo:**
        *   Banner principal ou seção de destaque (pode ser uma imagem representativa da loja ou uma promoção, se aplicável).
        *   Breve introdução sobre a Casas Brilar com link para a página "A Empresa".
        *   Destaque para as duas lojas (endereços curtos e talvez um ícone de mapa com link para a página "Localização").
        *   Chamadas visuais (Call-to-Action) para a "Loja Virtual" (link externo) e para o perfil no "Instagram".
        *   Possivelmente, uma pequena seção com ícones representando os principais diferenciais da loja (ex: variedade, bom atendimento, entrega rápida – baseado no texto de "A Empresa").
*   **A Empresa:
    *   **Layout:** Focado na legibilidade do texto.
    *   **Conteúdo:** Manter o texto institucional fornecido, revisando a formatação para melhor leitura na web (parágrafos mais curtos, uso de subtítulos se o texto permitir).
*   **Localização:
    *   **Layout:** Apresentação clara das duas unidades.
    *   **Conteúdo:**
        *   Para cada loja (Matriz e Filial):
            *   Nome da Loja (ex: Casas Brilar - Matriz Jd. Piratininga).
            *   Endereço completo e atualizado.
            *   Telefone e WhatsApp específicos da loja (se houver distinção, caso contrário, o geral).
            *   Horário de funcionamento.
            *   Mapa do Google Maps incorporado de forma responsiva e moderna.
*   **Contato:
    *   **Layout:** Informações de contato de fácil acesso e formulário claro.
    *   **Conteúdo:**
        *   Telefone principal: (11) 3656-6611.
        *   WhatsApp Loja 1: (11) 94011-7005 (Av. Pedro Lorena).
        *   WhatsApp Loja 2: (11) 94011-4848 (R. Maria Tomé de Caprio).
        *   E-mail SAC: sac@casasbrilar.com.br.
        *   Horário de atendimento geral: Segunda à Sábado, das 08:00 às 18:00. (Não abre aos domingos e feriados).
        *   Formulário de contato (Nome, E-mail, Telefone (opcional), Assunto, Mensagem) integrado com Formspree.
*   **Loja Virtual:** O link no menu principal direcionará para o MercadoShops em uma nova aba.

## 4. Design e Identidade Visual

*   **Inspiração:** Baseado nas referências pesquisadas (Castor Center, Obramax, e ideias visuais do Pinterest), buscando um visual profissional, confiável e moderno, adequado ao segmento de materiais de construção.
*   **Logo:** O logo fornecido (`logo.png`) será utilizado como elemento central da identidade visual.
*   **Cores:** A paleta de cores será derivada do logo (laranja, azul, preto/cinza), combinada com tons neutros (branco, cinza claro) para fundos e textos, garantindo bom contraste e legibilidade. O laranja e o azul podem ser usados como cores de destaque para botões e links importantes.
*   **Tipografia:** Serão escolhidas fontes do Google Fonts que sejam modernas, legíveis e adequadas para web. Uma fonte para títulos e outra para o corpo do texto.
*   **Imagens:** Além do logo, se o usuário puder fornecer fotos de boa qualidade das fachadas das lojas ou de projetos realizados, elas poderão ser incorporadas para enriquecer o visual.
*   **Responsividade:** O design será totalmente responsivo, adaptando-se a desktops, tablets e smartphones.
*   **Cabeçalho (Header):** Logo à esquerda, menu de navegação à direita (Home, A Empresa, Localização, Contato, Loja Virtual). Em telas menores, o menu se transformará em um menu "hambúrguer".
*   **Rodapé (Footer):** Conterá informações de contato resumidas (telefone principal, e-mail), link para o Instagram, link para a Loja Virtual, endereços resumidos das lojas (ou link para a página de Localização), e uma nota de direitos autorais (© Casas Brilar [ano atual]. Todos os direitos reservados).

## 5. SEO (Otimização para Motores de Busca)

*   Utilização de tags HTML semânticas.
*   Meta tags (title, description) otimizadas para cada página, utilizando palavras-chave relevantes para o negócio (ex: material de construção Osasco, Casas Brilar, etc.).
*   URLs amigáveis.
*   Otimização de imagens (compressão e texto alternativo).
*   Criação de um arquivo `robots.txt` e, se possível, um `sitemap.xml`.

## 6. Próximos Passos (Desenvolvimento)

1.  **Criar a estrutura base do projeto:** Pastas para HTML, CSS, JS, imagens.
2.  **Desenvolver o HTML base** para cada página com a estrutura definida.
3.  **Estilizar as páginas com CSS**, aplicando o design planejado e garantindo a responsividade.
4.  **Adicionar interatividades com JavaScript** (ex: menu mobile).
5.  **Integrar o formulário de contato** com o Formspree.
6.  **Incorporar os mapas** do Google Maps.
7.  **Realizar testes** em diferentes navegadores e dispositivos.
8.  **Validar com o usuário.**
9.  **Publicar no GitHub Pages.**

Este plano servirá como guia para o desenvolvimento do novo site. Qualquer sugestão ou alteração pode ser discutida.
