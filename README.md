# 🕵️‍♂️ dirsearch

This is a mirror of the original [dirsearch](https://github.com/maurosoria/dirsearch) repository. Dirsearch is a command-line tool designed to brute force directories and files in web servers.

## 🚀 Installation

### From source

```bash
# Clone the repository
git clone https://github.com/maurosoria/dirsearch.git

# Navigate to the project directory
cd dirsearch

# Install dependencies
pip3 install -r requirements.txt

# Run the tool
python3 dirsearch.py -u <URL> -e <EXTENSIONS>
```

### Using pip

```bash
pip3 install dirsearch
```

### Using Docker

```bash
# Build the Docker image
docker build -t "dirsearch:v0.4.3" .

# Run the tool
docker run -it --rm "dirsearch:v0.4.3" -u <URL> -e <EXTENSIONS>
```

##  बेसिक उपयोग

```bash
python3 dirsearch.py -u https://example.com -e php,html,js
```

For more information, please refer to the [original repository](https://github.com/maurosoria/dirsearch).