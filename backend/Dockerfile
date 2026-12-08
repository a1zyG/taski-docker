#      ,
#       Python 3.12.
FROM python:3.12

#      /app:      .
#      ,   . 
#     .
WORKDIR /app
#       /app

#      
#    (    /app).
COPY requirements.txt .

#      
#   .
RUN pip install -r requirements.txt --no-cache-dir

#     
#    ,   Dockerfile,
#       /app.
COPY . .

#      .
CMD ["python", "manage.py", "runserver", "0:8000"]
