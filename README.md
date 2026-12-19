# Ghost Game Store - APK project

GitHub is project se khud APK bana deta hai. Computer ya Android Studio ki zaroorat nahi.

## Files ek hi jagah (flat)

Repository mein sab files seedhi rakhi hain:

- index.html : store ka page
- snake.html : sample game
- package.json, capacitor.config.json : app ki settings
- .github/workflows/build-apk.yml : APK banane ka kaam

## Nayi HTML game jodna

1. Game ki file repository mein upload karo (jaise mygame.html).
2. index.html kholo (pencil dabao) aur GAMES list mein ek entry jodo:

   {id:'mygame',title:'My Game',type:'html',hue:30,tag:'Action',desc:'Kuch line description.',file:'games/mygame.html',apk:''}

3. Commit changes dabao. GitHub naya APK khud bana dega (5 se 8 minute).

## APK game jodna

APK ko Releases ya Google Drive par daalo, link copy karo, aur GAMES list mein entry jodo:

   {id:'other',title:'Other Game',type:'apk',hue:150,tag:'Racing',desc:'Description.',file:'',apk:'https://link-yahan'}

hue 0 se 360 ke beech ka number hai. Wo game ke card ka rang aur glow tay karta hai.

## APK ka link

Repository ke Releases mein Ghost-Game-Store.apk milegi. Us file ka link hi download link hai.

## Install

APK phone mein kholo. Phone "unknown source" ki permission maange to allow karo.
