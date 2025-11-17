# Instalação em Etapas para Windows

## Passo 1: PyTorch (Essencial)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

## Passo 2: Dependências principais  
pip install diffusers transformers accelerate safetensors

## Passo 3: Processamento de imagem
pip install pillow opencv-python scikit-image controlnet_aux

## Passo 4: Ciência de dados
pip install pandas matplotlib seaborn numpy

## Passo 5: Jupyter
pip install jupyter notebook

## Passo 6: Outras dependências
pip install graphviz

## Opcional: xformers (apenas se GPU compatível)
# pip install xformers

## Verificação
python -c "import torch; print(f'PyTorch: {torch.__version__}'); print(f'CUDA disponível: {torch.cuda.is_available()}')"