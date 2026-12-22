# Parking Lot System — Simple System Design

Yeh document project ko aasaan bhasha mein samjhata hai. Isse aap presentation, viva ya kisi teammate ko system samjhane ke liye use kar sakte hain.

## 1. Ek line mein system

Parkwise ek web app hai jahan driver apni gaadi park karke ticket le sakta hai, parking ka charge dekh aur pay kar sakta hai, aur Admin poore garage ki activity dekh sakta hai.

## 2. App kin logon ke liye hai?

### Normal user

- Account bana kar sign in karta hai.
- Ek account se alag-alag gaadiyan park kar sakta hai.
- Apne tickets, parking spot, floor, time, payment aur receipt dekh sakta hai.
- Doosre users ki parking details nahi dekh sakta.

### Admin

- Garage ke users aur parking sessions ka overview dekhta hai.
- Floor par vacant, occupied aur reserved spaces dekhta hai.
- Gaadi number ya status se records search kar sakta hai.
- Admin account start-up ke waqt alag se configure hota hai.

## 3. System ke main hisse

~~~text
+---------------------+       REST API        +----------------------+
| User / Admin        | --------------------> | Spring Boot Backend  |
| Browser mein React  | <-------------------- | Rules aur security   |
+---------------------+                       +----------+-----------+
                                                         |
                                                         | data save/read
                                                         v
                                              +----------------------+
                                              | PostgreSQL Database  |
                                              | Users, bays, tickets |
                                              | payments, messages   |
                                              +----------------------+
                                                         |
                                   optional connections  |
                          +----------------+-------------+-------------+
                          |                |                           |
                          v                v                           v
                    Razorpay          OpenAI Support                Twilio SMS
                    Payment           AI assistant                  Text message
~~~

**Simple meaning:** React screen par buttons aur pages dikhata hai. Spring Boot request check karke rules chalata hai. PostgreSQL permanent records rakhta hai. Razorpay, OpenAI aur Twilio sirf tab kaam karte hain jab unki settings/keys di jaati hain.

## 4. Gaadi park karne ka flow

~~~text
User vehicle number aur type deta hai
                |
                v
Backend check karta hai: kya yeh number pehle se PARKED hai?
          | Haan                 | Nahi
          v                      v
Request rokta hai       Compatible khaali bay dhoondhta hai
                                 |
                                 v
                     Bay ko lock karke ticket save karta hai
                                 |
                                 v
                User ko spot, floor aur entry time milta hai
~~~

1. User vehicle number aur type (bike, car, SUV, van ya truck) choose karta hai.
2. Backend number ko standard format mein laakar check karta hai ki us number ki active parking pehle se toh nahi.
3. Backend gaadi ke size ke hisaab se chhoti se chhoti compatible vacant bay chunta hai. Reserved bay customer ko assign nahi hoti.
4. Ticket aur bay ki state database mein ek saath update hote hain.
5. Screen par spot, floor aur entry time dikhte hain. Entry signal/barrier animation sirf screen par hoti hai.

## 5. Payment aur exit ka flow

~~~text
User "Pay & exit" dabata hai
             |
             v
Backend parking time aur rate se final charge nikalta hai
             |
             v
Sandbox payment ya configured Razorpay payment
        | fail/pending          | success
        v                       v
Gaadi parked rehti hai    Ticket EXITED, bay khaali
                                |
                                v
                     Thank-you message aur receipt
~~~

- Charge har ghante ke hisaab se round up hota hai; kam se kam ek ghante ka charge hota hai.
- Weekend par 20% extra charge lagta hai. New Year, Christmas aur configured festival date par 30% extra lagta hai.
- Razorpay use ho toh backend provider ka payment status/signature verify karta hai; sirf success confirm hone par hi exit karta hai.
- Payment fail ya pending ho toh ticket parked rehta hai aur bay occupied rehti hai.
- Payment successful ho toh backend ticket ko exit karta hai aur bay khaali kar deta hai.
- Receipt PDF mein milti hai. User apni activity se purani paid receipt bhi download kar sakta hai.

## 6. Database mein kya rakha jata hai?

| Record | Ismein kya hota hai? |
|---|---|
| User | Naam, phone number, password ka secure hash aur USER/ADMIN role |
| Parking slot | Floor, bay number, size aur AVAILABLE/OCCUPIED/RESERVED state |
| Parking session | Vehicle number/type, owner, bay, entry/exit time aur PARKED/EXITED state |
| Payment | Amount, method, result aur payment provider ka reference |
| Notification | User ke account mein parking confirmation aur thank-you message |

**Ticket** alag se duplicate record nahi hai; woh parking session ki user ko dikhne wali details hain.

## 7. Technology ka kaam

| Technology | Project mein role |
|---|---|
| React | Browser wala frontend: login, parking form, map, activity aur payment screen |
| Java + Spring Boot | Backend API: login, parking rules, payment verification, receipt aur admin access |
| PostgreSQL | Accounts, bays, sessions, payments aur notifications ka database |
| Docker Compose | Database, backend aur frontend ko local laptop par ek saath chalata hai |
| JWT | Login ke baad request ke saath bheja jaane wala temporary access token |
| Razorpay | Configure karne par hosted card checkout aur UPI payment link/QR |
| OpenAI API | Key set karne par Help & Support assistant ke jawab |
| Twilio | Configure karne par phone par SMS notifications |

## 8. Security aur duplicate parking se bachav

- Password database mein seedha nahi rakha jata; uska BCrypt hash rakha jata hai.
- Har normal user API se sirf apne tickets dekh sakta hai. Admin API alag role se protected hai.
- Same vehicle number ki duplicate active parking rokne ke liye backend check aur database ka unique rule dono hain.
- Do gaadiyan ek saath aayen toh bay select karte waqt database row lock use hota hai; ek bay do gaadiyon ko assign nahi honi chahiye.
- App card number/CVV ko khud collect ya save nahi karta. Configured Razorpay checkout card details leta hai.
- Real deployment se pehle apna JWT secret aur provider keys set karna zaroori hai. `.env.example` mein demo/blank settings hain.

## 9. Zyada traffic ke liye kya kiya gaya hai?

- Vehicle, ticket, payment aur slot status ke frequent searches ke liye database indexes hain.
- Bay allocation transaction aur row locking ke andar hota hai.
- Admin records pages mein load hote hain, ek hi baar saare records nahi.
- Database connection pool configurable hai.

**Limit:** Project ko 20,000 gaadiyon per day ke load par benchmark nahi kiya gaya. Itne traffic ke production use se pehle peak-time load test, database monitoring aur zarurat ke hisaab se monthly partitioning/read replicas plan karni hongi.

## 10. Local demo aur real services ka farq

- Bina payment keys ke app sandbox mode mein demo payment dikhata hai; paisa transfer nahi hota.
- Sandbox mein card, UPI aur cash demo options hain. Real/test payment ke liye configured Razorpay card ya UPI flow use hota hai.
- Real/test card aur UPI flow ke liye Razorpay test credentials chahiye.
- SMS bhejne ke liye Twilio credentials chahiye; warna parking details app ke account inbox mein rehti hain.
- AI key na ho toh basic parking-help replies milte hain; full multilingual AI ke liye OpenAI API key chahiye.
- Entry/exit barrier aur traffic lights UI animation hain; physical gate hardware connected nahi hai.
- Browser location permission milne par approximate coordinates browser mein dikhte hain. Is demo mein unse nearest garage nahi chuna jata.

## 11. App kaise start karein?

1. `parking-lot-system.zip` ko extract karein.
2. Docker Desktop start karein.
3. PowerShell/Terminal ko extracted `parking-lot-system` folder mein kholein.
4. Yeh command chalayein:

   ~~~powershell
   docker compose up --build
   ~~~

5. Browser mein `http://localhost:5173` kholein.
6. Pehle Admin account ke liye `.env.example` ki copy ka naam `.env` karein; usmein `ADMIN_PHONE` aur kam se kam 12 character ka `ADMIN_PASSWORD` bharein. Phir Docker command dobara chalayein.

## 12. Kisi ko 30 second mein samjhane ke liye

> “Is project mein React user ko parking website dikhata hai. Java Spring Boot backend login, vehicle number, slot allocation aur payment ke rules chalata hai. PostgreSQL mein users, bays, parking tickets aur payments save hote hain. User ke vehicle type ke hisaab se chhoti compatible bay milti hai. Payment successful hone tak ticket parked rehta hai; payment ke baad ticket exit hota hai aur bay dobara available ho jaati hai. Admin sab parking records dekh sakta hai, normal user sirf apne.”
