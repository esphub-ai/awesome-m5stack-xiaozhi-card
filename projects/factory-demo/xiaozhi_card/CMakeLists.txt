# Build the official M5Stack Xiaozhi Card firmware from immutable upstream source.
if(NOT CMAKE_BUILD_EARLY_EXPANSION)
    include(FetchContent)
    FetchContent_Declare(xiaozhi_card_src
        URL https://codeload.github.com/m5stack/XiaoZhi-Card/tar.gz/44aa2f2b91c3e938932bb41f670e984cf752b731
        URL_HASH SHA256=c9bf330190501a3a790a1c0e48c3f52b8c05a3a99f657e95cc71309faf17fd6c
        PATCH_COMMAND git apply --no-index --whitespace=nowarn "${CMAKE_CURRENT_LIST_DIR}/esphub.patch")
    FetchContent_GetProperties(xiaozhi_card_src)
    if(NOT xiaozhi_card_src_POPULATED)
        FetchContent_Populate(xiaozhi_card_src)
    endif()

    set(demo "${xiaozhi_card_src_SOURCE_DIR}/main")
    set(BOARD_TYPE "xiaozhi-card")
    set(BOARD_NAME "xiaozhi-card")

    if(CONFIG_LANGUAGE_ZH_TW)
        set(LANG_DIR "zh-TW")
    elseif(CONFIG_LANGUAGE_EN_US)
        set(LANG_DIR "en-US")
    elseif(CONFIG_LANGUAGE_JA_JP)
        set(LANG_DIR "ja-JP")
    else()
        set(LANG_DIR "zh-CN")
    endif()

    set(LANG_JSON "${demo}/assets/${LANG_DIR}/language.json")
    set(LANG_HEADER "${demo}/assets/lang_config.h")
    execute_process(
        COMMAND python3 "${xiaozhi_card_src_SOURCE_DIR}/scripts/gen_lang.py"
                --input "${LANG_JSON}"
                --output "${LANG_HEADER}"
        RESULT_VARIABLE gen_lang_result
    )
    if(NOT gen_lang_result EQUAL 0)
        message(FATAL_ERROR "Failed to generate ${LANG_HEADER} from ${LANG_JSON}")
    endif()

    file(GLOB lang_sounds "${demo}/assets/${LANG_DIR}/*.p3")
    file(GLOB common_sounds "${demo}/assets/common/*.p3")
    file(GLOB board_sources
        "${demo}/boards/${BOARD_TYPE}/*.cc"
        "${demo}/boards/${BOARD_TYPE}/*.c"
    )

    set(sources
        "${demo}/audio/audio_codec.cc"
        "${demo}/audio/audio_service.cc"
        "${demo}/audio/codecs/es8311_audio_codec.cc"
        "${demo}/audio/processors/audio_debugger.cc"
        "${demo}/audio/processors/no_audio_processor.cc"
        "${demo}/display/display.cc"
        "${demo}/display/epd_display.cc"
        "${demo}/protocols/protocol.cc"
        "${demo}/protocols/mqtt_protocol.cc"
        "${demo}/protocols/websocket_protocol.cc"
        "${demo}/mcp_server.cc"
        "${demo}/system_info.cc"
        "${demo}/application.cc"
        "${demo}/ota.cc"
        "${demo}/settings.cc"
        "${demo}/device_state_event.cc"
        "${demo}/main.cc"
        "${demo}/boards/common/backlight.cc"
        "${demo}/boards/common/board.cc"
        "${demo}/boards/common/button.cc"
        "${demo}/boards/common/dual_network_board.cc"
        "${demo}/boards/common/ml307_board.cc"
        "${demo}/boards/common/power_save_timer.cc"
        "${demo}/boards/common/wifi_board.cc"
        ${board_sources}
    )

    set_source_files_properties("${demo}/main.cc" PROPERTIES COMPILE_DEFINITIONS "app_main=xiaozhi_card_main")
    set(includes
        "${demo}"
        "${demo}/display"
        "${demo}/audio"
        "${demo}/protocols"
        "${demo}/boards/common"
        "${demo}/boards/${BOARD_TYPE}"
    )
endif()

idf_component_register(
    SRCS ${sources}
    EMBED_FILES ${lang_sounds} ${common_sounds}
    PRIV_INCLUDE_DIRS ${includes}
    PRIV_REQUIRES eh_agent driver esp_wifi esp_netif esp_event esp_http_client esp_http_server
        esp-tls esp_timer esp_lcd esp_psram esp_pm esp_partition app_update efuse mbedtls json
        nvs_flash fatfs sdmmc spi_flash pthread
    WHOLE_ARCHIVE
)

if(NOT CMAKE_BUILD_EARLY_EXPANSION)
    target_compile_definitions(${COMPONENT_LIB}
        PRIVATE BOARD_TYPE=\"${BOARD_TYPE}\" BOARD_NAME=\"${BOARD_NAME}\")
    target_compile_options(${COMPONENT_LIB} PRIVATE -Wno-missing-field-initializers)
endif()
