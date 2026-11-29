1. Сгенерировал api-key в elasticsearch
    curl -k -u elastic:"***************" -X POST "https://localhost:9200/_security/api_key" -H "Content-Type: application/json" -d '{"name": "filebeat-nginx-key"}'
2. Настроил подключение felebeate к elasticksearch по api-key
3. Загрузил индексы filebeate в elasticsearch
    sudo filebeat setup
4. Включил модули nginx и mysql
     sudo filebeat modules enable mysql
     sudo filebeat modules enable nginx
5. Внёс в них уточнение по файлам логов, которые надо читать
6. Добавил input для сбора логов из php.fm

   <img width="1830" height="739" alt="image" src="https://github.com/user-attachments/assets/c902d2c3-5d66-4dab-9fd7-ad386a64ccb2" />
   <img width="1830" height="739" alt="image" src="https://github.com/user-attachments/assets/2b4025c5-3e87-4340-9d80-72469b602c8b" />
   <img width="1830" height="739" alt="image" src="https://github.com/user-attachments/assets/a2f2776c-fc95-4cb0-9e16-b9a458b364c1" />


