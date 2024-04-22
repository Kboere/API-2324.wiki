# 🗓️ Week 2 | Continue
Deze tweede week ging heel snel voorbij en zag ik vooral op visueel vlak een grote verbetering. Waar ik vorige week op het feedback moment er niet bij was kreeg ik maandag juist veel inspiratie om lekker door te pakken met wat ik moest doen. Zo begon ik met de ogin functie en account pagina en met CSS stijling waarbij ik scroll driven animation ben gaan gebruiken.

## ⚙️ Week planning
|Welke dag? | Wat heb ik gedaan?|
|----------|-----------|
|Monday 08/04 | <ul><li>Login functie maken + session logic</li><li>registratie van user</li><li>Stijling van pagina's</li></ul> |
|Tuesday 09/04 | <ul><li>Toevoegen van bookmark functie V1</li><li>Toevoegen pop-ups van poster</li><li>Proberen live te zetten</li></ul> |
|Friday 12/04 | <ul><li>Feedback van Cyd</li><li>verder werken aan stijling</li><li>Live zetten via Render</li></ul> |

## ✅ Wat werkte goed of waar kwam ik tegen aan?
Deze week vond ik het heel fijn dat ik op visueel vlak veel verbetering zag. zo kon ik beter zien wat ik nog moest doen, maar daar zat wel een gevaarlijk punt aan omdat ik dan teveel al met details bezig ging zijn. Ook ben ik blij met de connectie van de database ook al is mij dat gezegd dat dat niet persee hoeft. Voor mijn gevoel wilde ik die uitdaging gewoon aangaan en snapte ik uiteindelijk ook goed hoe het werkt. Alles is nu nog in een "on-definitieve" fase zoals ik dat dan zou zeggen en ben ik puur bezig geweets met de werking van bepaalde functies.

Code waar ik dan bijvoorbeeld trots op ben is:

Scroll Driven Animations:
```CSS
ul#movies-container {
  width: var(--max-width);
  height: 100dvh;
  width: 100dvw;

  overflow-y: scroll;
  overflow-x: hidden;
  scroll-snap-type: y mandatory;

  & li {
    width: 100%;
    height: 100%;
    border-radius: 5px;
    list-style-type: none;
    scroll-snap-align: center;
    scroll-snap-stop: always;
    animation-timeline: view(block 100% 10%);

    animation-name: grow;
    animation-fill-mode: forwards;
    animation-duration: 1s;
    animation-timing-function: linear;
  }
}
```

Authenticatie van user:
```JS
// Middleware function to check if user is authenticated
const requireLogin = (req, res, next) => {
  if (req.session && req.session.userId) {
    return next();
  }
  res.redirect('/login');
};

// Apply authentication middleware to all routes except for login
app.use((req, res, next) => {
  if (req.path === '/login') {
    return next(); // Exclude login route from authentication requirement
  }
  requireLogin(req, res, next);
});
```

### **Dingen die ik heb geleerd deze week:**
- Login & session logic
- Scroll Driven Animations zijn vet & Satisfying!

## 👨🏻‍🔧 fixes & Feedback?
Aan het einde van deze week had ik feedback van Cyd. met een groepjes gingen we dan langs elkaars projecten en kreeg ik wat feedback.

**Feedback:**
- Ga zo door met wat je aan het doen bent
- kijken naar web transition api?
- bookmark functie werkend maken

**Fixes:**
- Logout functie maken in account pagina
- Bookmark functie werken maken (opslaan in DB)
- Stijling pop-up
