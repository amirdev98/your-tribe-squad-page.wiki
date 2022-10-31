Voorafgaand aan het bouwen hebben we onderling besproken wie welke onderdeel zou pakken aan de hand van onze gemaakte sketches. Via Github hebben we in het project leden aan taken kunnen koppelen. Daarbij is voor ieder onderdeel een aparte branch onstaan, zodat ieder onderdeel apart gepusht kon worden zonder dat we meteen in de problemen zouden komen. Met 4 branches zijn we aan de gang gegaan met het bouwen van onze squad-page.

![image](https://user-images.githubusercontent.com/81859699/197993029-b81a347f-1529-477b-893e-c0d2165dc2e6.png)

# Uitdelen van onze taken

Voor het uitdelen van onze taken waren we nog wel even aan het experimenteren. We wisten dat we zonder twijfel in aparte branches moesten gaan werken, anders werd het erg moeilijk om alles naar Git te pushen. Na enkele dagen konden we dan ook onze eerste Pull Request doen. De eerste 'section-team' branch moest eerst gemerged worden zodat er een voorbeeld was waar we overheen konden programmeren. Deze merge was succesvol gelukt, waardoor onze teamleden daarop verder konden gaan werken.

# Individueel Amir

Ik moest een section en een nav gaan maken


Dit is de HTML van onze Squadpage
```html
<!DOCTYPE html>
<html lang="nl">

<head>
  <meta charset="UTF-8" />
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Code Force squad page</title>
  <link rel="stylesheet" href="./styles/style.css" />
</head>

<body>
  <main>
    <section id="group-section" class="group-section">
      <ul>
        <!-- Content -->
        <li>
          <h2>Code Force</h2>
          <img src="./assets/squad.png" alt="Foto groep 1" />
          <button class="group-button" value="group1" aria-label="Show teamleden">
            Show team
          </button>
        </li>
        <li>
          <h2>Groep 2</h2>
          <img src="./assets/squad.png" alt="Foto groep 2" />
          <button class="group-button" value="group2" aria-label="Show teamleden">
            Show team
          </button>
        </li>
        <li>
          <h2>Groep 3</h2>
          <img src="./assets/squad.png" alt="Foto groep 3" />
          <button class="group-button" value="group3" aria-label="Show teamleden">
            Show team
          </button>
        </li>
        <li>
          <h2>Groep 4</h2>
          <img src="./assets/squad.png" alt="Foto groep 4" />
          <button class="group-button" value="group4" aria-label="Show teamleden">
            Show team
          </button>
        </li>
        <li>
          <h2>Groep 5</h2>
          <img src="./assets/squad.png" alt="Foto groep 5" />
          <button class="group-button" value="group5" aria-label="Show teamleden">
            Show team
          </button>
        </li>
      </ul>

      <button class="links" aria-label="Draai naar links">Links</button>
      <button class="rechts" aria-label="Draai naar rechts">Rechts</button>
    </section>
    <nav class="name-nav">
      <!-- Nav - Group 1 -->
      <ul id="group1" style="display: none">
        <!-- Lisnamt of team members Group 1 -->
        <li>
          <img src="./assets/fdnd-squad-c-Chris-van-der-Horst.JPG" alt="profiel-foto-chris" width="150" />
          <a href="http://chris.student.fdnd.nl">
            <h3>Chris van der Horst</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Tristan-de-Muijnck.jpg" alt="profiel-foto-tristan" width="150" />
          <a href="https://tristan.student.fdnd.nl">
            <h3>Tristan de Muijnck</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Oliver-Griep.JPG" alt="profiel-foto-oliver" width="150" />
          <a href="http://olivergriep.student.fdnd.nl/versie2">
            <h3>Oliver Griep</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Amir-Amerian.JPG" alt="profiel-foto-amir" width="150" />
          <a href="http://amir.student.fdnd.nl">
            <h3>Amir Amerian</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Fouad-Taissate.JPG" alt="profiel-foto-fouad" width="150" />
          <a href="http://fouad.student.fdnd.nl">
            <h3>Fouad Taissate</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Siem-Postmus.jpg" alt="profiel-foto-siem" width="150" />
          <a href="http://siem.student.fdnd.nl">
            <h3>Siem Postmus</h3>
          </a>
        </li>
      </ul>
      <!-- Nav - Group 2 -->
      <ul id="group2" style="display: none">
        <!-- List of team members Group 1 -->
        <li>
          <img src="./assets/fdnd-squad-c-Stefan-van-der-Kort.jpg" alt="profiel-foto-stefan" width="150" />
          <a href="http://stefan-vdkort.student.fdnd.nl">
            <h3>Stefan van der Kort</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Michelle-Hendriks.JPG" alt="profiel-foto-michelle" width="150" />
          <a href="https://profile.card.michelle.student.fdnd.nl">
            <h3>Michelle Hendriks</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Tessa-Viergever.jpg" alt="profiel-foto-tessa" width="150" />
          <a href="http://tessaviergever.student.fdnd.nl">
            <h3>Tessa Viergever</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Luuk-Brauckmann.JPG" alt="profiel-foto-luuk" width="150" />
          <a href="http://luukbrauckmann.student.fdnd.nl">
            <h3>Luuk Brauckmann</h3>
          </a>
        </li>
      </ul>

      <!-- Nav - Group 3 -->
      <ul id="group3" style="display: none">
        <li>
          <img src="./assets/fdnd-squad-C-Jalal-Toufik.JPG" alt="profiel-foto-jalal" width="150" />
          <a href="http://jalal.student.fdnd.nl/">
            <h3>Jalal Toufik</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Maika-Nguyen.JPG" alt="profiel-foto-maika" width="150" />
          <a href="https://maikangn.github.io/your-tribe-profile-card/">
            <h3>Maika Nguyen</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Fatih-Guler.JPG" alt="profiel-foto-fatih" width="150" />
          <a href="https://fatihg61.github.io/your-tribe-profile-card/">
            <h3>Fatih Güler</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Zenit-Araya.jpg" alt="profiel-foto-zenit" width="150" />
          <a href="https://zenitba.github.io/profile-card-zenit/">
            <h3>Zenit Araya</h3>
          </a>
        </li>
      </ul>
      <!-- Nav - Group 4 -->
      <ul id="group4" style="display: none">
        <li>
          <img src="./assets/fdnd-squad-c-Roelie-Jansen.jpg" alt="profiel-foto-roelie" width="150" />
          <a href="http://roelie.student.fdnd.nl/versie2/">
            <h3>Roelie</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Elina-Kniazian.jpg" alt="profiel-foto-elina" width="150" />
          <a href="http://learn.about.elina.student.fdnd.nl/">
            <h3>Elina</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Merel-Balk.jpg" alt="profiel-foto-merel" width="150" />
          <a href="https://merpderp36.github.io/your-tribe-profile-card/">
            <h3>Merel</h3>
          </a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Amber-vd-Reijden.JPG" alt="profiel-foto-amber" width="150" />
          <a href="https://amberhva.github.io/your-tribe-profile-amber/">
            <h3>Amber</h3>
          </a>
        </li>
      </ul>
      <ul id="group5" style="display: none">
        <li>
          <img src="./assets/fdnd-squad-c-Rick-Vellinga.jpg" alt="profiel-foto-rick" width="150"> 
          <a href="https://rickvellingaa.github.io/your-tribe-profile-card/"><h3>Rick</h3></a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Mokhtar-Akle.JPG" alt="profiel-foto-mokhtar" width="150"> 
          <a href="https://mokhtarakle.github.io/your-tribe-profile-card/"><h3>Mokhtar</h3> </a>
        </li>
        <li>
          <img src="./assets/fdnd-Squad-c-Daan-Carstens.jpg" alt="profiel-foto-daan" width="150">
          <a href="https://daancarst.github.io/your-tribe-profile-card-main/"><h3>Daan</h3></a>
        </li>
        <li>
          <img src="./assets/fdnd-squad-c-Yulan-Staal.JPG" alt="profiel-foto-yulan" width="150">
          <a href="https://yulanstaal3.github.io/your-tribe-profile-card/"><h3>Yulan</h3></a>
        </li></ul>
    </nav>
  </main>
  <script src="./scripts/script.js"></script>
</body>

</html>
```

```css
@@ -3,9 +3,9 @@ html {
  height: 100%;
  width: 100%;
  padding: 0;

  --base-margin: 5vw;
  --basis-tijd:.5s;

}

body {
@@ -29,29 +29,53 @@ main {
}

.name-nav {

  overflow: auto;
  width: 25%;
  height: 100%;
  display: none;
  align-items: center;
  justify-content: center;
  background: rgb(53, 185, 185);
  background: #D3CCE3;  /* fallback for old browsers */
  background: -webkit-linear-gradient(to right, #E9E4F0, #D3CCE3);  /* Chrome 10-25, Safari 5.1-6 */
  background: linear-gradient(to right, #E9E4F0, #D3CCE3); /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */

}

.name-nav h3{
  justify-content: space-around;
  display: flex;
  margin-left: 1em;
  font-family: 'Courier New', Courier, monospace;
  font-weight: 500;
  font-size: medium;
}

.name-nav ul{
  display: flex;
  flex-direction: column;
  list-style-type: none;
  margin: auto;
  padding: 0.5em;
  align-content: center;
}

.name-nav img {
  aspect-ratio: 1/1;
  object-fit: cover;
  border-radius: 50%;
  padding: 5px 0;
  scale: 0.7;
  box-shadow: 0px 5px 20px 3px rgba(0, 0, 0, 0.7);
}

.name-nav li{
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: space-evenly;
  background: rgba(139, 238, 232);
  box-shadow: inset 0px 0px 30px rgba(0, 0, 0, 0.3);
  border-radius: 10px;
  margin: 0.5em 0;
  width: 22em;
}

.name-nav ul li a {
  text-decoration-line: none;
  color: black;
}
.name-nav ul li a:hover {
  text-decoration-line: underline;
  color: black;
}
/*---------------*/
/* Group section */
/*---------------*/
.group-section {
  width: 100%;
  float: left;
  margin: auto;
  display: flex;
  align-items: center;
  justify-content: center;
```

