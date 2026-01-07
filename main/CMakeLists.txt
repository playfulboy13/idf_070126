idf_component_register(SRCS "main.c" "user_task.c" "mqtt.c"
INCLUDE_DIRS "."
REQUIRES driver freertos mqtt nvs_flash json esp_wifi) 