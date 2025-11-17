# Pipeline de Geração Text-to-Image com Stable Diffusion

## 📋 Visão Geral

Este projeto implementa um pipeline completo de geração de imagens text-to-image usando **Stable Diffusion**, desenvolvido como parte da disciplina de **Artificial Neural Networks and Deep Learning**.

## 🎯 Objetivos

- ✅ Construir pipeline completo Stable Diffusion (local/open-source)
- ✅ Gerar 5+ exemplos com variação de parâmetros
- ✅ Explicar arquitetura detalhada com diagramas
- ✅ Salvar imagens e metadados (CSV/JSON)
- ✅ Implementar técnicas avançadas (ControlNet, img2img)
- ✅ Produzir relatório final completo

## 🏗️ Estrutura do Projeto

```
gen-ai-project/
├── stable_diffusion_pipeline.ipynb    # Notebook principal
├── README.md                          # Este arquivo
├── RELATORIO_FINAL.md                # Relatório gerado automaticamente
├── generated_images/                  # Imagens geradas
│   ├── exp_01_[timestamp].png
│   ├── exp_02_[timestamp].png
│   └── ...
├── metadata/                          # Metadados dos experimentos
│   ├── all_experiments_results.csv
│   ├── all_experiments_results.json
│   └── [timestamp]_metadata.json
└── requirements.txt                   # Dependências (se necessário)
```

## 🚀 Instalação e Execução

### Pré-requisitos

- Python 3.8+
- Conda ou pip
- GPU NVIDIA (recomendado, >8GB VRAM)
- ~10GB espaço livre em disco

### Passo a Passo

1. **Clone o repositório:**
```bash
git clone https://github.com/SEU_USUARIO/stable-diffusion-project.git
cd stable-diffusion-project
```

2. **Instale as dependências:**
```bash
# Opção 1: Conda (recomendado)
conda create -n stable-diffusion python=3.10
conda activate stable-diffusion
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# Opção 2: Usar a célula de instalação no notebook
# Execute a primeira célula de código no Jupyter
```

3. **Execute o notebook:**
```bash
jupyter notebook stable_diffusion_pipeline.ipynb
```

4. **Execute todas as células sequencialmente**
   - A primeira execução baixará o modelo (~4GB)
   - Tempo total: 30-60 minutos (depende do hardware)

## 🧠 Arquitetura Implementada

### Componentes Principais:

1. **CLIP Text Encoder**
   - Modelo: ViT-L/14
   - Converte texto → embeddings [77, 768]

2. **UNet Denoiser**
   - Prediz ruído para remoção
   - Cross-attention com text embeddings
   - Time embeddings para controle de step

3. **VAE (Variational Autoencoder)**
   - Encoder: 512×512 → 64×64×4 (compressão 48x)
   - Decoder: latent space → imagem final

4. **Schedulers**
   - DDIM, Euler, DPM-Solver
   - Controlam processo de denoising

## 🎨 Experimentos Realizados

### Experimentos Básicos (6 casos):
1. **Paisagem Natural** - Montanhas ao pôr do sol
2. **Arte Fantástica** - Castelo flutuante nas nuvens
3. **Retrato Artístico** - Mago idoso com barba prateada
4. **Arquitetura Futurista** - Cidade cyberpunk noturna
5. **Natureza Microscópica** - Macro fotografia de gota de orvalho
6. **Arte Abstrata** - Composição geométrica com padrões fractais

### Técnicas Avançadas:
- **img2img**: Transformação guiada de imagens base
- **ControlNet**: Controle estrutural via detecção de bordas
- **Análise paramétrica**: CFG scale, steps, schedulers

## 📊 Resultados e Análises

- **Total de imagens geradas**: 6+ (básicas) + 4+ (avançadas)
- **Parâmetros analisados**: CFG scale, steps, schedulers, prompt length
- **Metadados completos**: Salvos em JSON e CSV
- **Visualizações**: Diagramas de arquitetura e análises estatísticas

## 📄 Documentação

### Arquivos Gerados:
- **Relatório Final**: `RELATORIO_FINAL.md` - Análise completa
- **Diagramas**: Arquitetura do Stable Diffusion
- **Metadados**: Informações de cada experimento
- **Imagens**: Resultados de todos os testes

### Links Úteis:
- [Stable Diffusion Paper](https://arxiv.org/abs/2112.10752)
- [Diffusers Documentation](https://huggingface.co/docs/diffusers/)
- [ControlNet Paper](https://arxiv.org/abs/2302.05543)

## 🔧 Configurações Testadas

| Parâmetro | Valores Testados | Recomendado |
|-----------|------------------|-------------|
| CFG Scale | 6.0 - 10.0 | 7.5 |
| Steps | 15 - 35 | 20-25 |
| Scheduler | DDIM, Euler, DPM | Euler |
| Resolution | 512×512 | 512×512 |

## ⚠️ Considerações

### Limitações:
- Requer GPU para performance adequada
- Modelos grandes (4-8GB download)
- Tempo de processamento variável
- Dependente da qualidade dos prompts

### Aspectos Éticos:
- Todos os prompts são seguros e apropriados
- Não gera conteúdo ofensivo ou inadequado
- Foco em aplicações artísticas e educacionais

## 🤝 Contribuições

Para melhorias e contribuições:
1. Fork o repositório
2. Crie uma branch para sua feature
3. Implemente as mudanças
4. Abra um Pull Request

## 📝 Licença

Este projeto é desenvolvido para fins educacionais como parte do curso de **Artificial Neural Networks and Deep Learning**.

## 👥 Autores

- **Seu Nome** - Implementação e documentação
- **Instituição** - Universidade/Curso
- **Data** - Novembro 2025

## 📞 Contato

Para dúvidas ou suporte:
- Email: seu.email@exemplo.com
- GitHub: [@seu-usuario](https://github.com/seu-usuario)

---

**🎯 Status do Projeto**: ✅ Completo - Todos os requisitos atendidos

**⭐ Destaques**:
- Pipeline completo e funcional
- Técnicas avançadas implementadas
- Documentação detalhada
- Análises estatísticas
- Código limpo e reproduzível