# Features already / to be implemented  
1. BIFUZ will save all the intents which led to a crash (not only the crashing intent)  
2. Try to overflow the buffer size accepted by adb while receiving an intent  
2.a. There is an old bug regarding this: [https://code.google.com/p/android/issues/detail?id=5878](https://code.google.com/p/android/issues/detail?id=5878)  
2.b. Running this python one liner:  
`os.system('adb -s 4CA634A7 shell am start -n com.google.earth/com.google.earth.EarthActivity -a ' + int(sys.argv[1])*'A' + ' -d '+int(sys.argv[2])*'D')`  
showed us the following results:  
The maximum size (sys.argv[1]+sys.argv[2]) in bytes must be around 1KB (everything larger, returns the following error message: error: service name too long)  
3. Sending null intents might be possible by passing the null keyword as action parameter within an intent call.  
Also, any other special characters may be sent using this method. They might be escaped using "\" character.  
4. Fuzzing template - to be implemented:  
`adb -s <DEVICE ID> shell am start`  
`-a <action - fuzzable>`  
`-c <category - fuzzable>`  
`-n <package>/<activity> -> fixed`  
`-f  0x00400000 -> fixed int -> range: -2147483648 - 2147483647`  
`-d <data-uri> - fuzzable`  
`-e <extra key - fuzzable> <extra value(s) - fuzzable>`  
