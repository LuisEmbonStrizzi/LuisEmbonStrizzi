# Hi, I'm Luis 👋

I'm a fourth-year AI Engineering student at Universidad de San Andrés, in Buenos Aires. I work mostly on computer vision, generative models and applications built on language models.

**I'm looking for an AI/ML internship.**

[Portfolio](https://luisembon.vercel.app) · [Résumé](https://luisembon.vercel.app/Luis_Embon_Strizzi_CV.pdf) · [LinkedIn](https://linkedin.com/in/luis-embon-strizzi) · [Email](mailto:luisembonstrizzi@gmail.com)

## Main projects

<p align="center">
  <a href="https://claude.ai/artifact/V9dHxzpLqeztyTBRwyVrna"><img src="images/hawkeye.webp" width="32%" alt="A clay court in 3D with a bounce marked: in by 99 cm"></a>
  <a href="https://cvae-roundabout-demo.vercel.app"><img src="images/roundabout.webp" width="32%" alt="Cars in a roundabout with the possible paths drawn for each one"></a>
  <a href="https://prompty-ashen-alpha.vercel.app"><img src="images/prompty.webp" width="32%" alt="Hackathon stage with a screen that reads First Place Ecommerce, Prompty"></a>
</p>

### 🎾 Hawkeye 2026: tennis line calls from a single camera

It watches the video of a clay-court match and says whether each bounce was in or out. On broadcasts it had never seen, it found 12 of 13 bounces and called 11 of those 12 correctly. University project, team of three; I trained the network that finds the court in the image.

**Under the hood:** a U-Net finds the court, so any point in the video becomes a position in meters, with about 5 cm of error in the area closest to the camera.

`Python` `PyTorch` `U-Net` `OpenCV` `YOLO` `NumPy` `pandas` · [See how it works](https://claude.ai/artifact/V9dHxzpLqeztyTBRwyVrna)

### 🚗 Roundabout: predicting where a car will go

It looks at two seconds of a car's movement and draws 20 possible paths for the next four. In our final test, when a car left the roundabout, the exit it rated most likely was the right one 99% of the time. University project, team of two.

**Under the hood:** a Conditional Variational Autoencoder, chosen after comparing 13 models, from simple physics to generative networks. On average, the closest of its 20 paths is 0.52 m from the real one (minADE₂₀).

`Python` `PyTorch` `CVAE` `scikit-learn` `NumPy` `pandas` · [Demo](https://cvae-roundabout-demo.vercel.app) · [Report](https://doi.org/10.5281/zenodo.21365671) · [Code](https://github.com/LuisEmbonStrizzi/cvae-trajectory-prediction)

### 🏆 Prompty: better listings for online sellers

It reads a product listing on Mercado Libre, Latin America's largest online marketplace, compares it with the best sellers and suggests a better title, description and images.

**First place in e-commerce** and second overall among 55 teams at the hackathon run by Anthropic, Kaszek and Digital House. The prize was US$30,000 in Claude API credits and US$2,000 in cash. We were a team of four; I made the AI and the backend.

**Under the hood:** a process built with Claude that reviews, researches, writes and generates images. DSPy improves its instructions by testing them on real products instead of tuning them by hand.

`Python` `Claude` `DSPy` `FastAPI` · [Try it](https://prompty-ashen-alpha.vercel.app)

## Other things I've made

- **[Skin condition classifier](https://scin-derma-demo.vercel.app)**: suggests which of 13 skin conditions a photo looks like. It runs in the browser, so the photo never leaves the device. `PyTorch` `Next.js`
- **[Paper Scout](https://paper-scout-gold.vercel.app)**: an agent that picks new AI papers every day and checks each fact against the source before publishing it. `Claude` `Next.js`
- **Dispute assistant**: a support agent for a made-up bank app. It finds the wrong charge, checks the rules and opens the case. You can watch it in [my portfolio](https://luisembon.vercel.app). `Claude` `FastAPI` `PostgreSQL` `MongoDB` `Docker`
- **Machine learning from scratch**: four course projects where I wrote the models by hand: [house prices](https://github.com/LuisEmbonStrizzi/housing-regression-from-scratch), [students who may need help](https://github.com/LuisEmbonStrizzi/student-risk-classification), [Japanese handwriting](https://github.com/LuisEmbonStrizzi/kuzushiji-neural-nets) and [grouping clothes](https://github.com/LuisEmbonStrizzi/fashion-mnist-unsupervised).

## What I work with

**Languages**

![Python](https://img.shields.io/badge/Python-1b335f?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1b335f?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-1b335f?style=for-the-badge&logo=javascript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-1b335f?style=for-the-badge)

**Machine learning and computer vision**

![PyTorch](https://img.shields.io/badge/PyTorch-1b335f?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1b335f?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1b335f?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-1b335f?style=for-the-badge&logo=pandas&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-1b335f?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-1b335f?style=for-the-badge&logo=ultralytics&logoColor=white)

**Language models**

![Claude](https://img.shields.io/badge/Claude-1b335f?style=for-the-badge&logo=claude&logoColor=white)
![DSPy](https://img.shields.io/badge/DSPy-1b335f?style=for-the-badge)

**Backend and web**

![FastAPI](https://img.shields.io/badge/FastAPI-1b335f?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-1b335f?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-1b335f?style=for-the-badge&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-1b335f?style=for-the-badge&logo=nextdotjs&logoColor=white)

**Data and infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1b335f?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-1b335f?style=for-the-badge&logo=mongodb&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-1b335f?style=for-the-badge&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1b335f?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-1b335f?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1b335f?style=for-the-badge&logo=githubactions&logoColor=white)
