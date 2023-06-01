## 1. Opretelse af docker image
1. Åben et terminal vindue.
1. Naviger til mappen hvor din Dockerfile eksistere ved brug af `cd` kommandoen.
1. Byg Docker imaged ved brug af `docker build . -t imagename:imagetag`
> `-t` lader os navngive og tagge vores images
1. Vent på Docker er færdig med at build dit image.
1. Nå docker er færdig med at build kommandoen verificer at der blevet opret et image ved at køre kommandoen `docker images`

<img width="1303" alt="image" src="https://github.com/Dumspy/TEC-Computerteknologi/assets/26513023/54c98041-12e0-4265-b0e6-158c5ca4c367">


## 2. Opretelse af docker container
1. Åben/Genbrug dit terminal vindue.
1. Opret containeren ved brug af `docker run -d --name name imagename:imagetag`
> `-d` fortæller docker at containeren skal køre i baggrunden dette lader os også forsætte med at bruge vores terminal
> `--name` lader os bestemme navnet på vores container

<img width="1303" alt="image" src="https://github.com/Dumspy/TEC-Computerteknologi/assets/26513023/43037060-bfe3-4a3a-9a9a-e3010ebd50b5">

## 3. Applikation under kørsel
<img width="1303" alt="image" src="https://github.com/Dumspy/TEC-Computerteknologi/assets/26513023/11e29aa0-e3d7-4a23-a95c-3e68fef61e7d">

## 4. Image pushed til dockerhub
Kommandoer for at push
dhu = dockerhub username
1. `docker login`
1. `docker tag imagename:imagetag dhu/imagename:imagetag`
1. `docker push dhu/imagename:imagetag`

<img width="1269" alt="image" src="https://github.com/Dumspy/TEC-Computerteknologi/assets/26513023/8cca53ec-82a0-47ad-9316-2426d9a0fa39">

## 5. Image pulled fra dockerhub
Kommando for at pull
dhu = dockerhub username
1. `docker pull dhu/imagename:imagetag`
<img width="1275" alt="image" src="https://github.com/Dumspy/TEC-Computerteknologi/assets/26513023/c49fda0c-dacc-4ac4-8bef-c793ec2557e3">

## 6. Kørsel af image fra dockerhub
<img width="1386" alt="image" src="https://github.com/Dumspy/TEC-Computerteknologi/assets/26513023/e7ed4ae1-892e-48bf-90af-01deac595fef">