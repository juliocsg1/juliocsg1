# Julio Cesar Gomes de Souza

Estudante do 3º ano do Técnico em **Desenvolvimento de Sistemas** na ETEC João Belarmino,
em Amparo–SP. **Procuro vaga de estágio ou júnior em desenvolvimento.**

Gosto de projetos que saem do exercício de aula: coisas que consomem API de verdade,
guardam dado em banco, tratam erro e rodam na mão de alguém. Os repositórios abaixo são
o que tenho de mais representativo — cada um com README explicando o que faz, como rodar
e onde estão as limitações.

## Projetos

| Projeto | O que é | Stack |
|---|---|---|
| [menu-easy-ai](https://github.com/juliocsg1/menu-easy-ai) | Cardápio digital com motor de recomendação que aprende com os pedidos aceitos | Node/Express · MySQL · scikit-learn · XGBoost |
| [pdv-desktop-csharp](https://github.com/juliocsg1/pdv-desktop-csharp) | Ponto de venda desktop com arquitetura em 3 camadas, backup/restore e logs | C# · WinForms · SQL Server · NLog |
| [socorro-sos-app](https://github.com/juliocsg1/socorro-sos-app) | App Android que envia SMS de emergência com a localização em um toque | Kotlin · Android SDK |
| [lol-adc-recommender](https://github.com/juliocsg1/lol-adc-recommender) | Recomenda o melhor ADC cruzando win rate, counters e sinergias do op.gg | Python · BeautifulSoup · rich |
| [riot-match-analytics](https://github.com/juliocsg1/riot-match-analytics) | Análise de partidas ranqueadas via Riot API: win rate e vantagem de ouro por ADC | Python · Riot API |
| [nano-url](https://github.com/juliocsg1/nano-url) | Encurtador de URLs com API REST e contagem de acessos | PHP · Laravel 12 |
| [escola-amparo-site](https://github.com/juliocsg1/escola-amparo-site) | Site institucional de uma escola de informática, com SEO e design tokens | HTML5 · CSS3 · Bootstrap 5 |

## Tecnologias

**Linguagens** — Python, C#, Kotlin, PHP, JavaScript, SQL, C++

**Back-end** — Node.js/Express, Laravel, ADO.NET, APIs REST

**Dados** — MySQL, SQL Server, pandas, scikit-learn, XGBoost

**Mobile** — Android nativo com Kotlin

**Front-end** — HTML5, CSS3, Bootstrap, Tailwind

**Ferramentas** — Git, Visual Studio, Android Studio, VS Code, XAMPP

## Um pouco do que aprendi nesses projetos

- **Tratar API como coisa instável.** No cliente da Riot API, respeitar o header
  `Retry-After` em vez de chutar um `sleep`, e separar erro que dá pra tentar de novo
  (5xx) de erro que não adianta insistir (401/403).
- **Não colocar credencial no código.** Chave de API e senha de banco vêm de variável de
  ambiente; o repositório traz só o `.env.example`.
- **Hash de senha é assunto sério.** No PDV, migrei de SHA256 com salt fixo para PBKDF2
  com salt aleatório por usuário — o que obrigou a tirar a comparação de senha de dentro
  da query SQL e trazer para a camada de negócio.
- **Separar camadas ajuda de verdade.** Quando a interface só fala com a regra de negócio
  e a regra de negócio só fala com o acesso a dados, trocar uma peça deixa de ser medo.

## Contato

- **LinkedIn** — [linkedin.com/in/juliocesargomesdesouza](https://www.linkedin.com/in/juliocesargomesdesouza/)
- **E-mail** — juliocesar.gssouza@gmail.com
- **Localização** — Amparo, São Paulo
