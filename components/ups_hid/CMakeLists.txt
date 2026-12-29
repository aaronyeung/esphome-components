idf_component_register(
    SRCS
        "control_button.cpp"
        "control_number.cpp"
        "protocol_apc.cpp"
        "protocol_cyberpower.cpp"
        "protocol_factory.cpp"
        "protocol_generic.cpp"
        "sensor_binary.cpp"
        "sensor_numeric.cpp"
        "sensor_text.cpp"
        "transport_esp32.cpp"
        "transport_factory.cpp"
        "transport_simulation.cpp"
        "ups_hid.cpp"
    INCLUDE_DIRS "."
    REQUIRES usb
    WHOLE_ARCHIVE
)
