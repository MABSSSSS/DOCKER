FROM python 

WORKDIR /myapp 

# COPY ./myapp.py .
# COPY ./server.txt .

# CMD ["python","myapp.py"]

# COPY ./api_demo.py .
COPY ./sql_demo.py .

RUN pip install pymysql
RUN pip install cryptography
# RUN pip install requests 

CMD ["python","sql_demo.py"]