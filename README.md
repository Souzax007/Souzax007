<p align="center">
  <img src="https://raw.githubusercontent.com/Souzax007/souzax-brand/main/03-banner-redes-sociais/og-image-1200x630.png" alt="SouzaX · Desenvolvimento, Inovação, Tecnologia" width="100%" />
</p>

<p align="center">
  <a href="https://souzax.site.je/"><img src="https://img.shields.io/badge/souzax.site.je-0A0A0A?style=for-the-badge&logo=googlechrome&logoColor=FF9500" alt="Site" /></a>
  <a href="https://github.com/Souzax007?tab=repositories"><img src="https://img.shields.io/badge/reposit%C3%B3rios-0A0A0A?style=for-the-badge&logo=github&logoColor=FF9500" alt="Repositórios" /></a>
  <a href="https://github.com/Souzax007/souzax-brand"><img src="https://img.shields.io/badge/marca%20SouzaX-0A0A0A?style=for-the-badge&logo=adobeillustrator&logoColor=FF9500" alt="Marca SouzaX" /></a>
</p>

## Oi, eu sou o Marcos

Sou desenvolvedor web e assino meus projetos como **SouzaX**.

Comecei a programar por curiosidade e fui continuando pela satisfação de ver algo que criei funcionando. Gosto de pegar uma ideia e levar do zero até o fim: a tela, a regra de negócio e o banco de dados.

No dia a dia o PHP é a linguagem que mais uso. Também trabalho com JavaScript, Python e Node.js, dependendo do que o projeto pede. Aprendo melhor na prática, então boa parte do que está aqui nasceu de uma ideia que eu quis testar ou de um problema que eu quis resolver.

Com o tempo o projeto deixou de ser só "funcionar" e passou a ser "funcionar sem abrir brecha". Comecei a estudar como as aplicações são atacadas (força bruta, sequestro de sessão, CSRF, clickjacking, vazamento de credencial) e hoje construo pensando nisso desde o login. Do outro lado, gosto de reconhecimento e OSINT: escrevi ferramentas que fazem buscas com Google Dorks e que varrem o GitHub catalogando ferramentas de segurança ofensiva, exploits e payloads.

Também fui para o mobile com React Native e Expo, e para integrações com APIs de verdade, como Open Finance, Google Drive e o próprio GitHub.

<p align="center">
  <b>Back-end</b><br><br>
  <img src="https://skillicons.dev/icons?i=php,nodejs,express,python,flask,mysql&theme=dark" alt="PHP, Node.js, Express, Python, Flask, MySQL" />
</p>

<p align="center">
  <b>Front-end e mobile</b><br><br>
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,bootstrap,react&theme=dark" alt="HTML, CSS, JavaScript, TypeScript, Bootstrap, React Native" />
</p>

<p align="center">
  <b>Infra e ferramentas</b><br><br>
  <img src="https://skillicons.dev/icons?i=linux,nginx,git,github,githubactions,vscode&theme=dark" alt="Linux, Nginx, Git, GitHub, GitHub Actions, VS Code" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Expo-0A0A0A?style=flat-square&logo=expo&logoColor=FF9500" alt="Expo" />
  <img src="https://img.shields.io/badge/Socket.IO-0A0A0A?style=flat-square&logo=socketdotio&logoColor=FF9500" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/PWA%20%2B%20Service%20Worker-0A0A0A?style=flat-square&logo=pwa&logoColor=FF9500" alt="PWA" />
  <img src="https://img.shields.io/badge/Open%20Finance%20(Pluggy)-0A0A0A?style=flat-square&labelColor=0A0A0A" alt="Open Finance" />
  <img src="https://img.shields.io/badge/Google%20Drive%20API-0A0A0A?style=flat-square&logo=googledrive&logoColor=FF9500" alt="Google Drive API" />
  <img src="https://img.shields.io/badge/GitHub%20API-0A0A0A?style=flat-square&logo=github&logoColor=FF9500" alt="GitHub API" />
  <img src="https://img.shields.io/badge/yt--dlp-0A0A0A?style=flat-square&logo=youtube&logoColor=FF9500" alt="yt-dlp" />
  <img src="https://img.shields.io/badge/FFmpeg-0A0A0A?style=flat-square&logo=ffmpeg&logoColor=FF9500" alt="FFmpeg" />
  <img src="https://img.shields.io/badge/aiohttp-0A0A0A?style=flat-square&logo=aiohttp&logoColor=FF9500" alt="aiohttp" />
  <img src="https://img.shields.io/badge/BeautifulSoup-0A0A0A?style=flat-square&logo=python&logoColor=FF9500" alt="BeautifulSoup" />
  <img src="https://img.shields.io/badge/scikit--learn-0A0A0A?style=flat-square&logo=scikitlearn&logoColor=FF9500" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Apache-0A0A0A?style=flat-square&logo=apache&logoColor=FF9500" alt="Apache" />
  <img src="https://img.shields.io/badge/phpMyAdmin-0A0A0A?style=flat-square&logo=phpmyadmin&logoColor=FF9500" alt="phpMyAdmin" />
  <img src="https://img.shields.io/badge/EAS%20Build-0A0A0A?style=flat-square&logo=expo&logoColor=FF9500" alt="EAS Build" />
</p>

### Segurança no que eu construo

<table>
  <tr>
    <th width="50%" align="left">Defesas que aplico</th>
    <th width="50%" align="left">Lado ofensivo: o que estudo e uso</th>
  </tr>
  <tr>
    <td valign="top">
      <b>Login e sessão</b><br>
      <sub>senha com <code>password_hash</code>, bloqueio por 15 min após 5 erros (força bruta), sessão que expira sozinha, cookies <code>HttpOnly</code>, <code>Secure</code> e <code>SameSite=Strict</code></sub>
      <br><br>
      <b>Requisições</b><br>
      <sub>token CSRF no login e na saída, cabeçalhos contra clickjacking, HTTPS com HSTS</sub>
      <br><br>
      <b>Segredos e servidor</b><br>
      <sub>credenciais em <code>.env</code> e fora do Git, usuário do MySQL com o mínimo de permissão, pastas internas bloqueadas no Apache e no Nginx</sub>
      <br><br>
      <b>Integridade</b><br>
      <sub>hash SHA-256 para validar backups, middlewares de autenticação nas rotas privadas da API</sub>
    </td>
    <td valign="top">
      <b>OSINT e Google Dorks</b><br>
      <sub>buscas avançadas com <code>site:</code>, <code>filetype:</code>, <code>intitle:</code> e outros operadores para achar o que está exposto</sub>
      <br><br>
      <b>Reconhecimento em massa</b><br>
      <sub>crawler assíncrono que varre o GitHub atrás de exploits, payloads e ferramentas de recon, remove duplicatas e guarda tudo em MySQL</sub>
      <br><br>
      <b>Mapeamento do arsenal</b><br>
      <sub>painel com ranking, histórico de varreduras e monitoramento das ferramentas encontradas</sub>
      <br><br>
      <b>Pensar como atacante</b><br>
      <sub>cada defesa da coluna ao lado nasceu de entender o ataque: força bruta, sequestro de sessão, CSRF, clickjacking e vazamento de credencial</sub>
    </td>
  </tr>
</table>

## Projetos que mais gosto

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Souzax007/souzax-financas"><b>SouzaX Finanças</b></a><br>
      <sub>PHP · JavaScript · PWA</sub>
      <p>Finanças pessoais com os dados reais do banco via Open Finance: saldo, fatura do cartão, gastos fixos, dívidas e relatórios. Instala no celular como app.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Souzax007/sgs-stream"><b>SGS Stream</b></a><br>
      <sub>PHP · MySQL · JavaScript</sub>
      <p>Central de mídia local para filmes, séries e músicas, no estilo dos serviços de streaming, só que com os seus próprios arquivos.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Souzax007/sgs-music"><b>SGS Music</b></a><br>
      <sub>PHP · MySQL · JavaScript</sub>
      <p>Player para a própria biblioteca de músicas, sem anúncios, com favoritos, histórico e reprodução por álbum ou aleatória.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Souzax007/backup-google-drive"><b>Backup no Google Drive</b></a><br>
      <sub>Python</sub>
      <p>Faz o backup das aplicações e manda direto para o Google Drive. Já existe pronto por aí, mas eu quis ter a minha.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Souzax007/shadow-index-web"><b>Shadow Index Web</b></a><br>
      <sub>JavaScript</sub>
      <p>Interface que organiza, filtra e mostra estatísticas do catálogo coletado pelo <a href="https://github.com/Souzax007/shadow-index">shadow-index</a>.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Souzax007/noticapture-app"><b>NotiCapture</b></a><br>
      <sub>TypeScript · Android</sub>
      <p>App Android que guarda todas as notificações que chegam no celular, para consultar depois.</p>
    </td>
  </tr>
</table>

## Em números

<p align="center">
  <img src="./assets/linguagens.svg" alt="Linguagem principal por repositório" width="100%" />
</p>

<p align="center">
  <img src="./assets/areas.svg" alt="Projetos por área" width="100%" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Souzax007&locale=pt_BR&hide_border=true&background=0A0A0A&ring=FF9500&fire=FF9500&currStreakNum=FFFFFF&currStreakLabel=FF9500&sideNums=FFFFFF&sideLabels=E6E6E6&dates=8B8B8B&stroke=333333" alt="Sequência de contribuições" width="100%" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Souzax007/Souzax007/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Souzax007/Souzax007/output/snake-light.svg" />
  <img alt="Cobrinha percorrendo o gráfico de contribuições" src="https://raw.githubusercontent.com/Souzax007/Souzax007/output/snake-dark.svg" width="100%" />
</picture>

## Agora

Estou reformulando o [meu portfólio](https://github.com/Souzax007/portfolio) e evoluindo a linha SGS. Quando bate uma ideia nova, ela costuma virar um repositório pequeno aqui antes de virar projeto de verdade.

Se quiser trocar uma ideia sobre algum projeto, me chama pelo [site](https://souzax.site.je/).

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/Souzax007/souzax-brand/main/01-icone-principal/souzax-icone-64x64.png" alt="SX" width="40" /><br>
  <sub>SouzaX · Desenvolvimento · Inovação · Tecnologia</sub>
</p>
