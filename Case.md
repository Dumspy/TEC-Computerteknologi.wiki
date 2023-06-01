## 1. Case
I need to cross-compile an app using a Linux toolchain. On Windows, I use WSL for this and it works great. Build time is much shorter than running a full VM. WSL may be the coolest thing Microsoft is doing with Windows. 

Is there something like this for Mac? I'll be using an M1 mini.

Thanks

## 2. Løsning forslag

### 1. Unix
Da både MacOS og Linux er unix systemer er der en chance for at de linux tools brugeren tidligere har brugt bare kan/vil køre uden problemmer på hans Mac
### 2. Github action
Hvis bare at køre dem på hans Mac ikke virker ville det være muligt at sætte en eller flere Github actions op til at automatisk køre diverse actions nå der sker noget ved repositoried. Github har både en masse færdige lavet actions men det er også muligt er lave sin egne
![image](https://github.com/Dumspy/TEC-Computerteknologi/assets/26513023/08c65f6b-5dd4-4bea-b162-6aa92b39fac2) 
### 3. VM
Hvis actions ikke er en holdbar løsning vil mit sidste forslag være at køre en type 2 vm ved endte at bruge [Virtual box](https://www.virtualbox.org/) eller [Multipass](https://multipass.run/)
