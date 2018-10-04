Welcome to the CODESYS-MQTT wiki!
TYPE COM_CONFIG :
STRUCT
	//max payload size
	MaxPayloadSize : UDINT := 2000;
	//max topic levels
	MaxTopicLevels:UINT := 25;
	//Max Topic elemt size
	MaxTopicElementSize:UINT:=255;
	
END_STRUCT
END_TYPE

TYPE MQTT_IN_OUT :
STRUCT
	In: POINTER TO PAKET_DATA;
	//in free true if free
	InFree: BOOL := TRUE;
	//time, date, impulse...
	TDI : CommonTypesAndFunctions.TIME_DATE_IMPULS_DATA;
	//TLS stuff data
	TLS_CONFIG : POINTER TO CommonTypesAndFunctions.TLS_CONFIG := 0;
	OUT:DATA_FROM_BROKER;

	BROKER_CONNECTED:BOOL;
	//Number of FB, auto increment
	FB_NO_AUTO:UINT;//
	//FBs count
	FB_NO_AUTO_COUNT:UINT;
	//FB Token
	FB_NO_AUTO_TOKEN:UINT := 1;
	//config for boot up
	COM_CONFIG:COM_CONFIG;
	(*client ID, only chars 0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
	System never can be anonymos
	*)
	ClientID:STRING(23):='CODESYS_MQTT';
	WillTopicBase:STRING(255) := 'MQTTWill';
	ClientWillTopic:STRING(30) := 'DEAD';
	ClientWillMessage:STRING(30) := 'DIED';
	//usage of dynamic RAM
	dynMemUsage:UDINT;
END_STRUCT
END_TYPE

TYPE SPLIT_TOPIC :
STRUCT
	//this is going to be a pointer to a array of pointer to stings  
	Topics:POINTER TO POINTER TO STRING;
	//count of vailid fields in the array
	ValidFields:UINT;
	
END_STRUCT
END_TYPE
