# 🫧 Bubble Pop Frenzy

Jogo Android nativo de estourar bolhas coloridas para crianças!

## 🎮 Como Jogar

- Bolhas coloridas sobem pela tela — toque para estourar antes que fujam!
- Combos consecutivos valem mais pontos
- Bolhas douradas ⭐ = +50 pontos
- Bolhas arco-íris 🌈 = +100 pontos  
- Bolhas bomba 💣 = perde vida se tocar!
- A velocidade aumenta a cada fase

## 📱 Como Abrir no Android Studio

1. Clone este repositório:
   ```
   git clone https://github.com/SEU_USUARIO/BubblePopFrenzy.git
   ```

2. Abra o Android Studio → `File > New > Project from Version Control`

3. Cole a URL do repositório e clique em **Clone**

4. Aguarde o Gradle sincronizar

## 🏗️ Gerar APK / AAB

**APK (para instalar diretamente):**
```
Build > Build Bundle(s) / APK(s) > Build APK(s)
```

**AAB (para publicar na Play Store):**
```
Build > Generate Signed Bundle / APK > Android App Bundle
```

## 📋 Requisitos

- Android Studio Hedgehog ou superior
- Android SDK 34
- Java 8+
- minSdk: 21 (Android 5.0+)

## 🗂️ Estrutura do Projeto

```
app/src/main/
├── java/com/bubblepop/frenzy/
│   ├── MainActivity.java       ← Tela inicial / menu
│   ├── GameActivity.java       ← Tela do jogo
│   ├── GameView.java           ← Loop do jogo (SurfaceView)
│   ├── Bubble.java             ← Modelo da bolha
│   ├── ParticleSystem.java     ← Efeitos de partículas
│   └── SoundManager.java       ← Sons gerados por AudioTrack
└── res/
    ├── layout/                 ← Layouts XML
    ├── drawable/               ← Backgrounds e ícones vetoriais
    ├── mipmap-*/               ← Ícones do launcher
    └── values/                 ← Cores, strings, temas
```

## ✨ Funcionalidades

- ✅ Loop de jogo com SurfaceView (60 FPS)
- ✅ 4 tipos de bolhas com comportamentos diferentes
- ✅ Sistema de partículas para efeito de pop
- ✅ Sons gerados via AudioTrack (sem arquivos externos)
- ✅ Sistema de combo
- ✅ 3 dificuldades (Fácil / Médio / Difícil)
- ✅ Progressão por fases com velocidade crescente
- ✅ Recorde salvo localmente (SharedPreferences)
- ✅ Tela de Game Over com detecção de novo recorde
