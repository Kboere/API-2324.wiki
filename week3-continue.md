# 🗓️ Week 3 | Continue
De laatste week om echte uitdaging aan te pakken is denk ik wel zo'n beetje aangebroken. Volgende week Dinsdag moet ik al namelijk gaan presenteren dus veel tijd heb ii niet meer. Gelukkig heb ik al wat en ben ik blij met de progressie, maar zou wel andere dingen op mijn lijstje nog willen doen. Ik wilde namelijk me bezig gaan houden met het definitief maken van de stijling en aan web api's gaan werken.
Toch verliep dat net iets anders als dat ik misschien wel had gehoopt maar ben zeker niet ontevreden.

## ⚙️ Week planning
|Welke dag? | Wat heb ik gedaan?|
|----------|-----------|
|Monday 15/04 | <ul><li>PWA maken van idee</li><li>Live zetten van project (Gelukt!)</li><li>Onderzoek welke web api's te gebruiken</li><li>kleine code fixes</li></ul> |
|Tuesday 16/04 | <ul><li>pop-up logic + stijling definitief maken</li><li>Push notificaties api</li></ul> |
|Friday 19/04 | <ul><li>Feedback van Declan</li><li>verder werken aan push notificaties</li><li>bookmark function met localStorage werken maken</li></ul> |

## ✅ Wat werkte goed of waar kwam ik tegen aan?
Op maandag ben ik gaan onderzoeken welke web api's mij vet leken om te gaan gebruiken. In mijn gedachte dacht ik aan web transitions, sharing van content etc. maar ben toch een andere weg ingeslagen. Via een online artikel en MDN zag ik, hoe je een PWA on maken van je project en hoe je dan met een service worker moest werken en een manifest.json. allemaal nieuwe dingen die ik nog nooit van heb gehoord dus die uitdaging wilde ik wel aangaan. En met succes ook want mijn project is nu ook een PWA geworden.

Daarnaast dacht ik ook hoe ver het zou zijn als je push meldingen zou krijgen. Voor de functie die ik nu heb zijn deze niet echt nodig maar vond het vooral interessant hoe je dit kan implementeren en ben hier dus deze week ook mee gaan testen. Enige jammere is dat ik de push notificaties uiteindelijk heb losgelaten omdat ik fouten kreeg die ik niet begreep en daarvan wat stress ervaarde omdat ik vrijdag dus hoorde dat ik donderdag al moest presenteren. eigenlijk hebben we 3 weken gehad voor dit project, wat wel redelijk kort is.

Code waar ik dan bijvoorbeeld trots op ben is:

Manifest.json voor PWA:
```JSON
{
    "name": "CineGram v2",
    "short_name": "CineGram",
    "description": "A instagram clone for movies",
    "icons": [
      {
        "src": "/appicons/appicon-192x192.png",
        "sizes": "192x192",
        "type": "image/png"
      },
      {
        "src": "/appicons/appicon-512x512.png",
        "sizes": "512x512",
        "type": "image/png"
      }
    ],
    "start_url": "/",
    "scope": "/",
    "display": "standalone",
    "orientation": "portrait",
    "lang": "en",
    "dir": "ltr",
    "service_worker": {
      "src": "/js/service-worker.js",
      "scope": "/"
    }
  }
```

Push notifications (een deel):
```JS
// service-worker.js
// urlB64ToUint8Array is a magic function that will encode the base64 public key
// to Array buffer which is needed by the subscription option
const urlB64ToUint8Array = base64String => {
  const padding = '='.repeat((4 - (base64String.length % 4)) % 4)
  const base64 = (base64String + padding).replace(/\-/g, '+').replace(/_/g, '/')
  const rawData = atob(base64)
  const outputArray = new Uint8Array(rawData.length)
  for (let i = 0; i < rawData.length; ++i) {
    outputArray[i] = rawData.charCodeAt(i)
  }
  return outputArray
}
// saveSubscription saves the subscription to the backend
const saveSubscription = async subscription => {
  // const SERVER_URL = 'http://localhost:2222/save-subscription'
  const response = await fetch('/save-subscription', {
    method: 'post',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(subscription),
  })

  if (!response.ok) {
    throw new Error(`Server responded with status: ${response.status}`);
  }

  return response.json()
}
self.addEventListener('activate', async () => {
  // This will be called only once when the service worker is activated.
  try {
    const applicationServerKey = urlB64ToUint8Array(
      'Geheime code die ik niet laat zien ;)'
    )
    const options = { applicationServerKey, userVisibleOnly: true }
    const subscription = await self.registration.pushManager.subscribe(options)
    const response = await saveSubscription(subscription)
    console.log(response)
  } catch (err) {
    console.log('Error', err)
  }
})


// index.js
// const check = () => {
//   if (!('serviceWorker' in navigator)) {
//     throw new Error('No Service Worker support!')
//   }
//   if (!('PushManager' in window)) {
//     throw new Error('No Push API Support!')
//   }
// }

// // I added a function that can be used to register a service worker.
// const registerServiceWorker = async () => {
//   console.log('Registering service worker...')
//   const swRegistration = await navigator.serviceWorker.register('/js/service-worker.js'); //notice the file name
//   return swRegistration;
// }

// const requestNotificationPermission = async () => {
//   const permission = await window.Notification.requestPermission();
//   // value of permission can be 'granted', 'default', 'denied'
//   // granted: user has accepted the request
//   // default: user has dismissed the notification permission popup by clicking on x
//   // denied: user has denied the request.
//   if(permission !== 'granted'){
//       throw new Error('Permission not granted for Notification');
//   }
//   console.log("permission for push notification:", Notification.permission)
// }

// const showLocalNotification = (title, body, swRegistration) => {
//   const options = {
//       body,
//       // here you can add more properties like icon, image, vibrate, etc.
//   };
//   swRegistration.showNotification(title, options);
// }

// const main = async () => {
//   check();
//   const swRegistration = await registerServiceWorker();
//   const permission =  await requestNotificationPermission();
//   showLocalNotification('This is title', 'this is the message', swRegistration);
// }
// main();
```

localStorage functie voor bookmarks:
```JS
Function to handle button click
function handleClick(button) {
  // Get the value of the attribute for this button
  const attributeValue = button.getAttribute('data-movieid');

  // Check if attributeValue exists
  if (attributeValue) {
    // Check if the attribute is already stored
    const stored = localStorage.getItem(attributeValue);
    if (stored) {
      // If already stored, remove it and change button color
      localStorage.removeItem(attributeValue);
      console.log('Attribute removed from local storage:', attributeValue);
      button.classList.remove('stored-color');
      button.classList.add('default-color');
    } else {
      // If not stored, store it and change button color
      localStorage.setItem(attributeValue, 'true');
      console.log('Attribute saved to local storage:', attributeValue);
      button.classList.remove('default-color');
      button.classList.add('stored-color');
    }
  } else {
    console.error('Attribute not found');
  }
}

// Get all buttons with the class 'myButton'
const bookmarkedBtn = document.querySelectorAll('.bookmark-btn');
console.log('bookmarkedBtn:', bookmarkedBtn);

// Loop through each button and add click event listener
bookmarkedBtn.forEach(button => {
  button.addEventListener('click', () => handleClick(button));

  // Check if the attribute is stored in local storage for this button
  const stored = localStorage.getItem(button.getAttribute('data-movieid'));
  if (stored) {
    // Change button color if attribute is stored
    button.classList.remove('default-color');
    button.classList.add('stored-color');
  }
});
```

### **Dingen die ik heb geleerd deze week:**
- Het maken van een PWA
- Push notificaties zijn moeilijker dan je denkt
- Tijd is kostbaar dus blijf niet te lang hangen bij een probleem
- gebruik maken van localStorage

## 👨🏻‍🔧 fixes & Feedback?
Aan het einde van deze week had ik feedback van Declan. Met een groepjes gingen we dan langs elkaars projecten en kreeg ik wat feedback.

**Feedback:**
- Focus je op de kleine details
- Maak de bookmark functie werkend met je DB
- visueel dingen zoals navbar, icons lettertype en gootte fixen

**Fixes:**
- bookmark functie werkend met DB
- animaties & stijling fixes