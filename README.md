# projeto-graduacao
SISTEMA DE VISÃO COMPUTACIONAL PARA A LEITURA DE CÓDIGOS DE VAGÕES UTILIZANDO DEEP LEARNING 

datasets dividido em pastas:
- <b>pasta datasets</b> - contém datasets usados para testes dos OCRs
- [drive - datasets](https://drive.google.com/drive/folders/18Ad2Wk905S8JOM20YH-0gAVyzCunYuvJ?usp=drive_link) - contém os datasets do treinamento YOLO que não puderam ser salvos no github pelo tamanho deles  

<b>YOLO</b>:
- contém os notebooks usados para os treinamentos tanto no v5 quanto no v8-obb (inclui modelo usado para o treinamento do yolov8-obb)

<b>OCRs</b>:
- contém os notebook usados para implementacao da análise dos OCRs
- o primeiro usando os BBs horizontais
- o segundo usando os BBs inclinados (contém também as respostas obtidas com a inferência resultando do treinamneto do YOLOv8-OBB)

<b>Resultados</b>:
- contém as pastas de resultados do treinamento do YOLOv8-OBB e da inferência obtida com a melhor época deste treinamento. 