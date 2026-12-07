# ishod2_1
git clone https://github.com/gban-cmd/ishod2_1.git
cd ishod2_1
mkdir Frontend
mkdir Backend
cd Frontend
npm i -g @quasar/cli
npm init quasar
cd quasar-project/
quasar new page UnosKorisnikaPage
quasar dev
poveznica stranice: http://localhost:9000/
cd ..
cd ..
cd backend
node index.js

u rested link je http://127.0.0.1:3000/korisnik, izabrana je metoda POST, te u JSON uneseno ime:"Gabriel" i prezime:"Ban", odgovor je 200 OK i ispisano je Gabriel Ban

cd ..
git add .
git commit -m "komit bez funkcije"
git push
cd Frontend/
cd quasar-project/
