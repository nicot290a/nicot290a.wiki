Welcome to the nicot290a wiki!
#!/bin/bash

#set -x

if [[ -z "$1" || -z $2 ]]; then
        echo "Debe utilizar ./itera_servers.sh [lista] [script]"
	echo ""
	exit
fi

DATE=$(date +"%Y%m%d%H%M")
LOG=itera_servers.log

if [[ -f $LOG ]]; then
	cp $LOG $LOG.$DATE
	echo "" > $LOG
else
	touch $LOG
fi

while true;
do
        #clear
        read -p "Ingrese usuario   : " USR
        read -p "Ingrese contrasena: " PAS
        echo
        echo "Se utilizara usuario/contrasena:   $USR/$PAS"
        read -p "Es correcto [y/n]?" yn
        case $yn in
                [Yy]* ) break;;
                [Nn]* ) echo "no";;
                * ) echo "Responda yes o no";;
        esac
done

while read SERVER
do
	echo -e "$SERVER"
	echo -n "$SERVER|" >> $LOG

	#sshpass -p $PAS scp hx-xagt-linux.tar $USR@$SERVER:/tmp
	#sshpass -p $PAS scp server_bb_10.85_FQDN.txt $USR@$SERVER:/tmp
	#sshpass -p '$PAS' ssh -o StrictHostKeyChecking=no -o ConnectTimeout=1 -o ConnectionAttempts=1 -T $USR@$SERVER 'bash -s' < $2 $USR $PAS >> $LOG 2>&1
	sshpass -p $PAS ssh -o StrictHostKeyChecking=no -o ConnectTimeout=1 -o ConnectionAttempts=1 -T $USR@$SERVER 'bash -s' < $2 >> $LOG 2>&1
	

done < $1