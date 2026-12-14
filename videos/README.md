# Vídeo de Fundo - Página Home

## Instruções para adicionar o vídeo

Adicione seu vídeo de fundo gerado por IA nesta pasta com o nome **`tech-background.mp4`** ou **`tech-background.webm`**.

### Requisitos do vídeo:

- **Formato recomendado**: MP4 (H.264) ou WebM
- **Resolução sugerida**: 1920x1080 (Full HD) ou 4K
- **Duração**: 10-30 segundos (será reproduzido em loop)
- **Tamanho do arquivo**: Otimizado para web (idealmente < 10MB)
- **Conteúdo**: Elementos relacionados aos serviços de TI:
  - Servidores e infraestrutura de rede
  - Conexões digitais e dados em movimento
  - Nuvem e computação em nuvem
  - Códigos e desenvolvimento
  - Segurança cibernética
  - Automação e tecnologia empresarial

### Ferramentas para gerar vídeos com IA:

1. **RunwayML** (https://runwayml.com) - Gen-2
2. **Pika Labs** (https://pika.art)
3. **Stable Video Diffusion**
4. **Leonardo.AI** (Motion)
5. **Kaiber**

### Prompts sugeridos para geração de vídeo:

- "Modern technology infrastructure with servers, cloud computing, network connections, digital data flowing, cybersecurity shields, dark blue and cyan colors, professional corporate style, cinematic"
- "Abstract digital transformation, data centers, cloud storage, automated systems, network switches, fiber optic cables, futuristic IT environment, corporate tech aesthetic"
- "Server room with rack servers, blinking lights, network cables, digital holograms of data, cloud icons, secure lock symbols, professional IT infrastructure, cinematic lighting"

### Otimização do vídeo:

Para otimizar o tamanho do arquivo, use ferramentas como:
- **HandBrake** (compressão de vídeo)
- **FFmpeg** (linha de comando)

Comando FFmpeg para otimizar:
```bash
ffmpeg -i input.mp4 -vcodec libx264 -crf 28 -preset slow -vf scale=1920:1080 tech-background.mp4
```

### Nota:
Se você não tiver um vídeo ainda, a página continuará funcionando normalmente com o fundo gradiente existente.
