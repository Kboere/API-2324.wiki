# 🗓️ Week 4 | Continue
De laatste week op kleine details en gekke dingen toe te voegen is aangebroken. Ook het bijwerken van de ReadMe moet gebeuren en zo zijn er nog wat dingen waar je liever niet over nadenkt in deze week (omdat dit de saaie dingen zijn ;) ). Zoals vorige week tijdens de feedback ronde tegen mij werd gezegd is dat ik me nu moet gaan focussen op de functionaliteiten die ik heb en die afmaken. En dat heb ik ook gedaan!

## ⚙️ Week planning
|Welke dag? | Wat heb ik gedaan?|
|----------|-----------|
| Monday 22/04 | <ul><li>Bookmark functie werkend met DB</li><li>ReadMe updaten</li><li>Stijling van icons en tekst</li></ul> |
| Tuesday 23/04 | <ul><li>Web share api fixen</li><li>laatste documentatie dingetjes</li></ul> |

## ✅ Wat werkte goed of waar kwam ik tegen aan?
Waar ik al 2 weken tegen aan zat te hikken (misschien beetje overdreven) was de bookmark functie werken krijgen die bij de "ingelogde user hoort. Via de localStorage  was het mij vrijdag wel gelukt, maar dan slaat het dus niet op elke apparaat op en dat wilde ik wel werkend krijgen. Met hulp van Cyd en Declan is mij dit ook gelukt. Het ging mij eerst vooral om de logica die ik aar niet begreep maar kreeg toevallig een idee van hoe ik het kon oplossen.

Op de laatste dag ben ik ook nog bezig geweest met de web share api. Dit was eigenlijk verrassend makkelijk en werkte voor in mijn pwa heel goed. de chrome browser waarop ik sit support het niet.

Code waar ik dan bijvoorbeeld trots op ben is:

updating bookmark functie:
```JS
// handle bookmarking
app.post('/', async (req, res) => {
  try {
    const movies = await fetchMovies(process.env.API_TOKEN);
    const { movieId, title, releaseDate, overview, voteAverage, voteCount, popularity, poster } = req.body;
    const userId = req.session.userId;

    userIdObject = new ObjectId(userId);
    const userLoggedIn = await users.findOne({ _id: userIdObject });

    // Check if the post already exists for the current user
    const existingPost = await posts.findOne({ movieId, userId });

    if (existingPost) {
      // If the post exists, delete it (unbookmark the movie)
      await posts.deleteMany({ movieId, userId });

      // Now use userIdObject in your update query
      if (userIdObject) {
        await users.updateOne(
          { _id: userIdObject },
          { $pull: { bookmarkedMovies: parseInt(movieId) } }
        );
      } else {
        console.error('userId is not a valid ObjectId:', userId);
      }

      res.render('pages/index', { movies, message: 'verwijderd', userId: userId, user: userLoggedIn });
    } else {
      // If the post doesn't exist, save it (bookmark the movie)
      const postData = {
        movieId: movieId,
        userId: userId,
        title: title,
        releaseDate: releaseDate,
        overview: overview,
        voteAverage: voteAverage,
        voteCount: voteCount,
        popularity: popularity,
        poster: poster,
        bookmarked: true,
      };

      await posts.insertOne(postData);

      // Update user document to include the bookmarked movie
      await users.updateOne(
        { _id: userIdObject },
        {
          $addToSet: { bookmarkedMovies: parseInt(movieId) }, // Add movieId to the bookmarkedMovies array
        },
        { upsert: true } // Creates the field if it doesn't exist
      );

      res.render('pages/index', { movies, message: 'toegevoegd', userId: userId, user: userLoggedIn });
    }
  } catch (error) {
    console.error('Error:', error);
    res.status(500).json({ error: 'Failed to process request' });
  }
});
```

Web share api:
```JS
const sharePoster = document.querySelectorAll('.movie-info-head h2');
const imgPoster = document.querySelectorAll('.movie-poster img');
const sharing = document.querySelectorAll('.bxs-share');

// Check if Web Share API is supported
if (navigator.share) {
  sharing.forEach((share, index) => {
    share.addEventListener('click', async () => {
      try {
        const title = sharePoster[index].textContent;
        const url = imgPoster[index].src;

        await navigator.share({
          title: title,
          text: 'Check out this movie!',
          url: url,
        });
      } catch (error) {
        console.error('Error sharing:', error);
      }
    });
  });
} else {
  sharing.forEach((share, index) => {
    share.addEventListener('click', async () => {
      // Display a message to the user alert
      alert('Web Share API is not supported in your browser');
    });
  });

}
```

### **Dingen die ik heb geleerd deze week:**
- CRUD operators en andere parameters voor MongoDB

## 👨🏻‍🔧 fixes & Feedback?
Deze week zal ik de feedback niet meer kunnen toepassen maar heb nog wel wat fixes die ik anders had willen doen:

- Push notificaties werkend maken. 
- registreren van gebruikers
- nog meer CSS effecten
- werken met GSAP
- Andere web api gebruiken
