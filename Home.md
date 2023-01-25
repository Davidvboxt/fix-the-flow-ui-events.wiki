Welcome to the fix-the-flow-ui-events wiki!

1#
![1](https://user-images.githubusercontent.com/112856021/214536659-198acb78-df8b-4efc-837d-a4f5adf6ae72.jpg)

De button draait naar links en vervolgens naar recht. Dit zorgt voor een spin beweging. Hiervoor gebruik ik eerst rotate 360deg dan rotate 190deg en als laatst rotate 360deg.

2#
![2](https://user-images.githubusercontent.com/112856021/214536691-5a5ac482-894a-4b0a-b5a1-2bdc4a8196d8.jpg)

De button beweegt naar links en vervolgens naar rechts. Dit zorgt voor een escape beweging. Ik zorg er eerst voor dat die een klein beetje naar links gaat door transform: translatex(-5rem) en daarna naar rechts met transform: translatex(50rem).

3#
![3](https://user-images.githubusercontent.com/112856021/214536703-58237a15-30e9-4be6-a44c-9f6f5e6275c7.jpg)

De button wordt steeds groter zodra je erop klikt. Het lijkt nu alsof hij bijna ontploft. Hiervoor gebruik ik 3 frames die steeds een grotere padding aan de button geeft. Eerst geef ik padding: 0.4em 0.8em, dan padding: 0.8em 1.2em; en als laatst padding: 1.2em 1.6em;

4#
![4](https://user-images.githubusercontent.com/112856021/214537219-eb2abee8-73f0-4dfa-ba84-5ce39dc87848.jpg)

De button wordt steeds kleiner zodra je erop klikt. Het lijk nu alsof hij steeds krimpt. Hiervoor gebruik ik 3 frames die steeds een kleinere padding aan de button geeft. Eerst geef ik padding: 0.4em 0.8em, dan padding: 0.2em 0.6em; en als laatst padding: 0.1em 0.4em;

5#
![5](https://user-images.githubusercontent.com/112856021/214536961-ebb7fbc5-f1a0-49ee-8604-4bcc09686bd8.jpg)

De button krijgt een andere vorm zodra je erop klikt. Het lijk alsof het groter wordt doormiddel van een vervorming. Hiervoor gebruik ik 3 frames die steeds een andere border-radius geeft. Eerst border-radius(--pill), dan border-radius 1*var(--pill) en als laatst border-radius var(--pill).

6#
![6](https://user-images.githubusercontent.com/112856021/214537238-26c1a3dd-66c8-42a0-8172-f1300c49b38b.jpg)

De button beweegt aan de zijkanten op en neer zodra je erop klikt. Dit zorgt voor een schud animatie. Hiervoor gebruik ik 6 frames die steeds een andere rotate deg geeft aan de button. 

7#
![7](https://user-images.githubusercontent.com/112856021/214537262-0d35a3a8-52f3-46e4-84d9-e59a10e69c47.jpg)

De button krijgt een andere kleur zodra je erop klikt. Dit zorgt voor een disco animatie. Hiervoor gebruik ik 3 frames die steeds een andere background-color meegeeft. Eerst background-color: var(--highlight-primary) en vervolgens background-color: var(--secondary).

8#
![8](https://user-images.githubusercontent.com/112856021/214537290-c6c3bfef-dd68-47e6-8c9c-e000911cefbf.jpg)

De button gaat naar beneden zodra je erop klikt. Dit zorgt voor een vallende animatie. Hiervoor gebruik ik 2 frames die steeds een andere transform translatey meegeef. Eerst transform: translatey(-5rem) en daarna transform: translatey(50rem).

9#
![9](https://user-images.githubusercontent.com/112856021/214537309-2192ce8a-195c-4661-bf0d-683e2efa9b08.jpg)

Zodra je op de button klikt wordt de button ingedrukt en beweegt het omhoog. Dit zorgt voor een spring animatie. Hiervoor gebruik ik 3 frames die steeds een andere transform scale en translatey meegeeft. 

10#
![10](https://user-images.githubusercontent.com/112856021/214537345-8b89a577-8f35-420c-a1ac-172a88bb7859.jpg)

De laatste button veranderd ook van form zodra je erop klikt. Dit zorgt voor een vervormde animatie. Ik gebruik 4 frames die steeds de border-radius veranderd. 


