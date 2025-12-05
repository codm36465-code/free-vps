name: Free VPS with DNS

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Update system
      run: |
        sudo apt update && sudo apt upgrade -y
        sudo apt install -y docker.io

    - name: Start VPS container
      run: |
        docker run -d -p 22:22 --name vps ubuntu sleep 1000000

    - name: Show VPS IP
      run: |
        echo "Your VPS IP:"
        curl ifconfig.me
        
