How to delete all node and relationship
Match (n) detach delete n

How to delete particular node on basis of id
Match (n) where id(n)={id} delete n

Process to dumb data
stop neo4j service 
run this code  -> sudo neo4j-admin dump --database=graph.db --to=/home/simran/Documents/

How to reload that data 
stop service -> sudo service neo4j stop
sudo neo4j-admin load --from=/home/simran/Downloads/graphone.db.dump --database=graph.db --force
then start service -> sudo service neo4j start

shivangi@shivangi-bg1:/var/lib/neo4j/data/databases$ sudo rm -rf graph.db
shivangi@shivangi-bg1:/var/lib/neo4j/data/databases$ cp /var/graph.db .
shivangi@shivangi-bg1:/var/lib/neo4j/data/databases$ cp -r /var/graph.db .
shivangi@shivangi-bg1:/var/lib/neo4j/data/databases$ sudo cp -r /var/graph.db .
