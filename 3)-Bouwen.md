Eerst heb ik gewerkt aan de sidebar van de pagina. Dit staat in een `<aside>` element 
```html
    <aside>
      <header>
        <img src="assets/logo.png" alt="CrossMarx Logo" />
        <div class="logo-text-container">
          <span>Crossmarx</span>
          <span>Handprint & Footprint</span>
        </div>
      </header>
      <nav>
        <ul>
          <li><a href="index.html" class="active">Dashboard</a></li>
          <li><a href="index.html">Medewerkers</a></li>
          <li><a href="index.html">Aandeelhouders</a></li>
          <li><a href="index.html">Leveranciers</a></li>
          <li><a href="index.html">Omgeving</a></li>
          <li><a href="index.html">Klanten</a></li>
        </ul>
      </nav>
    </aside>
```

In deze sidebar maak ik eerst een simpel logo in een `<header>` element (wij hebben geen logo gekregen van onze opdrachtgever). Daaronder gebruik ik een `<nav>` element voor mijn navigatie. Omdat ik mij gefocust heb op een specifieke pagina voor deze leertaak, zijn alle links in de navigatie nog gekoppeld aan de index pagina.