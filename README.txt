CONVERSÃO DO page.tsx PARA HTML ESTÁTICO

Arquivos principais:
1. 01-index.html  -> página HTML completa convertida do TSX.
2. 02-estilos.css -> ajustes visuais extras.
3. 03-script.js   -> inicialização dos ícones Lucide.
4. assets/        -> logos substitutas/temporárias em SVG.

Como abrir:
- Dê dois cliques em 01-index.html no computador.
- Para publicar, envie a pasta inteira mantendo os arquivos juntos.

Observações:
- O arquivo original usava Next.js, React, Tailwind e lucide-react.
- Na versão HTML, foi usado Tailwind via CDN e Lucide via CDN.
- Como você enviou apenas o page.tsx, as imagens originais importadas de @/img não vieram junto. Por isso, coloquei logos SVG temporárias na pasta assets.
- Se você tiver as imagens originais eclin_new.svg, dcomp-logo.jpg e ufs-logo.png, pode substituir os arquivos na pasta assets e ajustar os caminhos no HTML se necessário.
