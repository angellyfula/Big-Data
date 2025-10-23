Tarea 3 - Procesamiento de Datos con Hadoop, Spark y Kafka

Descripción General

Este proyecto implementa un entorno Big Data basado en Hadoop, Apache Spark y Apache Kafka, con el objetivo de realizar procesamiento Batch sobre datos relacionados con casos de COVID-19.

El archivo principal batch_covid.py ejecuta un análisis mediante PySpark, demostrando la integración de las herramientas del ecosistema Big Data.

Configuración del Entorno
1. Creación de Usuarios

Se crean los usuarios necesarios para la administración del sistema:

sudo adduser hadoop
sudo adduser vboxuser
sudo usermod -aG sudo hadoop

2. Instalación de Java 17
sudo apt update
sudo apt install openjdk-17-jdk -y
java -version

3. Instalación de Hadoop

Descarga y descompresión:

sudo mv hadoop-3.3.6 /usr/local/hadoop


Configuración de variables:

export HADOOP_HOME=/usr/local/hadoop
export PATH=$HADOOP_HOME/bin:$PATH


Verificación:

hadoop version

4. Instalación de Spark

Descarga y configuración:

sudo tar -xzf spark-3.5.0-bin-hadoop3.tgz -C /opt/
sudo mv /opt/spark-3.5.0-bin-hadoop3 /opt/spark


Variables de entorno:

export SPARK_HOME=/opt/spark
export PATH=$SPARK_HOME/bin:$PATH


Verificación:

pyspark

5. Instalación y Ejecución de Kafka

Descompresión y configuración:

sudo tar -xzf kafka_2.13-3.7.0.tgz -C /opt/
sudo mv /opt/kafka_2.13-3.7.0 /opt/kafka


Iniciar Zookeeper:

cd /opt/kafka
bin/zookeeper-server-start.sh config/zookeeper.properties


Iniciar Kafka:

cd /opt/kafka
bin/kafka-server-start.sh config/server.properties


Verificar versión:

kafka-topics.sh --version

6. Configuración de Variables de Entorno

Archivo ~/.bashrc o ~/.profile:

# Java, Hadoop y Spark
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export SPARK_HOME=/opt/spark
export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$SPARK_HOME/bin:$PATH


Actualizar variables:

source ~/.bashrc

7. Ejecución del Script Batch

Archivo: batch_covid.py

Ejecución
python3 batch_covid.py

Descripción del Script

Crea una sesión Spark (SparkSession)

Carga un conjunto de datos CSV sobre COVID

Realiza operaciones de filtrado, agrupamiento y conteo

Genera resultados agregados (por país, región, o fecha)

Muestra resultados en consola o los guarda en formato CSV/Parquet

Mensajes esperados

Advertencias de puertos SparkUI (4040-4043)

Confirmación del inicio de la sesión Spark

Resultados del análisis en consola

8. Resultados Esperados

Correcta inicialización del entorno Spark.

Ejecución exitosa del procesamiento Batch.

Lectura de los datos COVID y generación de estadísticas.

Integración funcional entre Hadoop, Spark y Kafka.

Autor

Angelly Katherine Fula Morales
Universidad Cooperativa de Colombia
Tarea 3 – Big Data
2025