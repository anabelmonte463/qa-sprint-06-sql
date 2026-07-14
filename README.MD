Projeto 6 — Sprint 6
Visão geral

Este projeto consolida práticas de linha de comando (Linux) para inspeção de logs e consultas SQL para análise de dados (corridas de táxi e clima). Inclui criação de estrutura de pastas, filtros por status HTTP, e agregações por empresa. 

Objetivos

Localizar ocorrências específicas em logs Apache via grep. 

Organizar eventos HTTP 4xx/5xx em diretórios dedicados. 

Executar consultas SQL para contagens, filtros por empresa e cruzamentos com período. 

Estrutura do projeto
bug1/
└── events/
    ├── 400.txt
    └── 500.txt
logs/
└── 2019/
    └── 12/
        ├── apache_2019-12-18.txt
        └── apache_2019-12-21.txt


Estrutura criada e utilizada nas tarefas de logs. 

Pré-requisitos

Ambiente Unix-like (Linux/macOS) com grep, wc, head, tail. 

Banco de dados SQL com tabelas cabs, trips, weather_records. 

1) Logs — comandos e resultados
1.1 Encontrar registros por IP/padrão
# Listar e navegar
ls logs/2019/12
cd logs/2019/12

# Buscar linhas começando com 233.201
grep '^233.201' *.txt

# Busca recursiva no diretório alvo
grep -R '^233.201.' ~/logs/2019/12


Saída (amostra):

apache_2019-12-18.txt:233.201.188.154 - - [18/12/2019:21:46:01 +0000] "DELETE /events HTTP/1.1" 403 3971
apache_2019-12-21.txt:233.201.182.9  - - [21/12/2019:21:56:20 +0000] "PATCH /users  HTTP/1.1" 400 4118


1.2 Estrutura de diretórios e seleção de linhas 4xx/5xx
# Criar pastas
mkdir bug1
mkdir bug1/events

# Selecionar do arquivo base do dia
grep ' [45]00 ' ~/logs/2019/12/apache_2019-12-30.txt > ~/bug1/main.txt

# Dividir por código
grep " 400 " bug1/main.txt > bug1/events/400.txt
grep " 500 " bug1/main.txt > bug1/events/500.txt


Verificações:

wc ~/bug1/events/400.txt
head -3 ~/bug1/events/400.txt
tail -3 ~/bug1/events/400.txt

wc ~/bug1/events/500.txt
head -3 ~/bug1/events/500.txt
tail -3 ~/bug1/events/500.txt


Exemplos de saída (amostras):

# 400.txt
172  1720 13860 /home/morty/bug1/events/400.txt
80.57.170.51 - - [30/12/2019:21:35:12 +0000] "DELETE /users HTTP/1.1" 400 3623
...
203.106.235.105 - - [30/12/2019:22:12:38 +0000] "DELETE /events HTTP/1.1" 400 4158

# 500.txt
156  1560 12554 /home/morty/bug1/events/500.txt
64.250.112.189 - - [30/12/2019:21:35:13 +0000] "PUT /parsers HTTP/1.1" 500 4639
...
107.188.33.199 - - [30/12/2019:22:12:59 +0000] "POST /parsers HTTP/1.1" 500 2833


2) SQL — consultas e tabelas
2.1 Contagem total de carros (táxis)
SELECT COUNT(*) AS cnt
FROM cabs;


Retorna o número total de registros em cabs. 

2.2 Empresas com menos de 100 carros
SELECT
  COUNT(*) AS cnt,
  company_name
FROM cabs
GROUP BY company_name
HAVING COUNT(*) < 100
ORDER BY cnt DESC;


Amostra de resultados:

 cnt | company_name
-----+----------------------------------------------
  97 | Nova Taxi Affiliation Llc
  89 | Patriot Taxi Dba Peace Taxi Associat
  85 | Blue Diamond
 ...
   1 | 3011 - 66308 JBL Cab Inc.
(51 rows)


2.3 Classificação do clima por hora (Good/Bad)
SELECT
  ts,
  CASE
    WHEN description LIKE '%rain%' OR description LIKE '%storm%' THEN 'Bad'
    ELSE 'Good'
  END AS weather_conditions
FROM weather_records
WHERE ts >= '2017-11-05 00:00:00'
  AND ts <= '2017-11-05 23:59:59';


Amostra de resultados (24 linhas):

2017-11-05 00:00:00 | Good
2017-11-05 01:00:00 | Bad
...
2017-11-05 23:00:00 | Good


2.4 Corridas por empresa no período
SELECT
  cabs.company_name,
  COUNT(trips.trip_id) AS trips_amount
FROM cabs
JOIN trips
  ON trips.cab_id = cabs.cab_id
WHERE CAST(trips.start_ts AS date)
      BETWEEN '2017-11-15' AND '2017-11-16'
GROUP BY company_name
ORDER BY trips_amount DESC;


Amostra de resultados:

Flash Cab                         | 19558
Taxi Affiliation Services         | 11422
Medallion Leasin                  | 10367
...
3556 - 36214 RC Andrews Cab       |     2
(64 rows)


Como reproduzir

Preparar logs em ~/logs/2019/12/ e executar os comandos da seção Logs. 

Configurar banco com as tabelas cabs, trips, weather_records e rodar as consultas da seção SQL. 

Resultados e métricas principais

Eventos 400: arquivo com 172 linhas (exemplo de dia analisado). Eventos 500: 156 linhas. 

Top empresas por corridas: Flash Cab, Taxi Affiliation Services, Medallion Leasin, etc., no recorte 2017-11-15 a 2017-11-16. 

Boas práticas adotadas

Uso de regex ancorado (^233.201) para precisão em IPs. 

Canalização simples e arquivos intermediários (main.txt) para triagem e auditoria. 

CASE semântico para classificar clima a partir de descrições textuais. 

Próximos passos

Parametrizar a data-alvo via variável de ambiente ou script.

Adicionar testes rápidos de integridade (ex.: grep -E ' HTTP/1\.[01]" (400|500) ').

Criar views para consultas frequentes (empresas_sub100, trips_por_empresa_periodo).

Licença

Uso acadêmico/educacional conforme o contexto da Sprint.
