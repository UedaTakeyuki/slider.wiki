## structure



```
################################
# Sensor Part
################################
[sensors]

# [sensors.sensor_driver_name]
#  sensor_driver_name is a python file name without .py extension which should have read() function returns following dictionary:
#  {name: value,...}
 
# data = [[name、unit、send、save],...]
#  This parts indicate the result of read() function of the corresponding driver, how to send the value, and how to save the value 
#    name: The name which the sensor value will be sent and saved by.
#    unit: The unit which the sensor value will be sent and saved by.
#    send: The python file name without .py extension which should have send() function called with the value, or keep blank in case no need to send.
#    save: The python file name without .py extension which should have save() function called with the value, or keep blank in case no need to save.

  [sensors.mh_z19] # driver file is "mh_z19"
  data = [["CO2","ppm","gen_sender","gen_saver"]]

  [sensors.dht22]
  data = [["temp","℃","gen_sender","gen_saver"],
  				["humidity","%","gen_sender","gen_saver"],
  				["humiditydeficit","g/㎥","gen_sender","gen_saver"],
         ]

  [sensors.htu21d]
  data = [["temp","℃","gen_sender","gen_saver"],
  				["humidity","%","gen_sender","gen_saver"],
         ]

################################
# Camera Part
################################
[imaging]
# data [[イメージ種別、デバイス数、送信、保存],...]
# イメージ種別 = [ "pic" | "movie" ]
# デバイス数 = [ "one" | "all" | "dummy"]

	[imaging.uvc]
#	data =["pic","one","gen_pic_sender", "gen_pic_saver"]
#	data =["pic","all","gen_pic_sender", "gen_pic_saver"]
	data =["pic","dummy","gen_pic_sender", "gen_pic_saver"]
```