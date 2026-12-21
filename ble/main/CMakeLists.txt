set(srcs "main.c" "mqtt_pub.c" "mqtt_sub.c" "ble_spp_server.c")

idf_component_register(SRCS "${srcs}" INCLUDE_DIRS ".")
