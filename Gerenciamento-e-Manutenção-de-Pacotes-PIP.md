
# Gerenciamento e Manutenção de Pacotes PIP

Fonte: https://packaging.python.org/tutorials/packaging-projects/

Esse documento segue as instruções do link acima, caso falte alguma informação aqui, você pode
se referir à essa página, e, se possível, sugerir uma alteração na página.

## 1) Instalando dependências 

### setuptools

Utilizado para a definição de informações sobre o pacote, no arquivo ```setup.py```. Lá são especificados dados como nome do pacote, versão, descrição, url, dependências, licença, etc.

```
$ pip install setuptools
```

### build

Utilizado para construir os arquivos que serão distribuídos para o repositório de onde os participantes do laboratório irão baixar o código que estamos distribuindo.

```
$ pip install build
```

### twine

Usado para publicar o pacote no repositório onde o comando pip vai buscar o nosso código.

```
$ pip install twine
```

## 2) Criando arquivos para distribuição

O repositório do nosso módulo de verificação de respostas já contém todos os arquivos necessários para distribuição. Para atualizar a versão do pacote no repositório do pip primeiro deve-se criar os arquivos de distribuição com:

```
$ python -m build
```

Se tudo deu certo, dois arquivos devem aparecer na pasta ```dist/```. Garanta que os únicos dois arquivos são os de versão mais recente.

## 3) Subindo arquivos de distribuição

Uma vez que os arquivos foram gerados na pasta ```dist/```:

```
$ python3 -m twine upload --repository pypi dist/*
```

O comando irá pedir por um usuário e senha. Quando autorizado, o upload dos arquivos se iniciarão e a versão do pacote será atualizada no repositório do pip.

O pacote pode ser instalado através do comando:

```
$ pip install furg-imef-verificador-respostas 
```

Ou atualizado com:

```
$ pip install --upgrade furg-imef-verificador-respostas
```