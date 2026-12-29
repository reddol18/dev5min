---
layout: post
title: "라즈베리파이 피코 W BLE 통신 — 마이크로파이썬으로 스마트폰과 블루투스 연결하기"
description: "라즈베리파이 피코 W의 BLE(저전력 블루투스)로 와이파이 없이 스마트폰에 센서값을 보내는 방법입니다. 준비물, central·peripheral·advertising 개념, 마이크로파이썬 전체 코드와 실제 소비 전류를 정리했습니다."
date: 2025-04-08
lastmod: 2026-12-29
feature_image: ../images/20250408/1.png
author: "김민석"
categories: [Dev, Others]
tags: [arduino,raspberrypi,pico,ble,bluetooth,dust]
---
라즈베리파이 피코 W는 와이파이 없이 BLE(저전력 블루투스)만으로 스마트폰과 데이터를 주고받을 수 있습니다. 피코 W를 단말(peripheral)로 두고 마이크로파이썬 예제 코드를 올린 다음, 스마트폰의 BLE 스캐너 앱으로 접속하면 됩니다.

이 글에서는 아두이노로 읽은 미세먼지 값을 피코 W가 BLE로 스마트폰에 보내는 예제를 다룹니다.

## 준비물

| 준비물 | 용도 |
|---|---|
| 라즈베리파이 피코 W | BLE 송신. W가 붙지 않은 피코에는 무선 기능이 없습니다 |
| 마이크로파이썬 | 피코 W에 올릴 실행 환경. `bluetooth` 모듈을 씁니다 |
| 스마트폰과 BLE 스캐너 앱 | 접속해서 값 확인 |
| 아두이노와 먼지센서 | 이 글의 예제에서만 필요. UART로 측정값을 보냅니다 |

## 와이파이 대신 BLE를 쓴 이유

지난 시간에 [라즈베리파이 피코를 아두이노 와이파이 모듈처럼 사용하는 방법](/rpi-pico-as-wlan-module)을 소개했었는데요. 라우터가 없으면 통신이 어렵다는 최대의 단점이 있었습니다. 그래서 집에서 나가면 먼지 측정을 할 수가 없었어요.

결국 블루투스를 쓰게 되었는데, 다행히도 제가 사용하는 라즈베리파이 피코 W는 BLE를 지원하더군요. 이번에는 피코를 아두이노의 블루투스 모듈처럼 써보겠습니다.

## BLE 기본 개념: central, peripheral, advertising

[마이크로파이썬 공식 BLE 예제](https://github.com/micropython/micropython/tree/master/examples/bluetooth)를 이해하려면 세 가지 개념이 필요합니다.

| 용어 | 뜻 | 이 글에서는 |
|---|---|---|
| central | 접속을 거는 중앙 장치 | 스마트폰 |
| peripheral | 값을 제공하는 단말 장치 | 라즈베리파이 피코 W |
| advertising | 단말이 자기 존재를 주변에 알리는 동작 | 피코 W가 "dust"라는 이름으로 알림 |

## 1단계: BLE 단말 코드를 ble.py로 저장하기

사실상 위의 예제 코드를 그대로 가져왔습니다. 2단계 코드가 `from ble import`로 불러오기 때문에, 피코 W에 `ble.py`라는 이름으로 저장해야 합니다.

```python
from micropython import const
import struct
import bluetooth
import time

_ADV_TYPE_FLAGS = const(0x01)
_ADV_TYPE_NAME = const(0x09)
_ADV_TYPE_UUID16_COMPLETE = const(0x3)
_ADV_TYPE_UUID32_COMPLETE = const(0x5)
_ADV_TYPE_UUID128_COMPLETE = const(0x7)
_ADV_TYPE_UUID16_MORE = const(0x2)
_ADV_TYPE_UUID32_MORE = const(0x4)
_ADV_TYPE_UUID128_MORE = const(0x6)
_ADV_TYPE_APPEARANCE = const(0x19)

_ADV_MAX_PAYLOAD = const(31)

_IRQ_CENTRAL_CONNECT = const(1)
_IRQ_CENTRAL_DISCONNECT = const(2)
_IRQ_GATTS_WRITE = const(3)

_FLAG_READ = const(0x0002)
_FLAG_WRITE_NO_RESPONSE = const(0x0004)
_FLAG_WRITE = const(0x0008)
_FLAG_NOTIFY = const(0x0010)

_UART_UUID = bluetooth.UUID("10000001-1000-1000-1000-100000000000")
_UART_TX = (
    bluetooth.UUID("10000003-1000-1000-1000-100000000000"),
    _FLAG_READ | _FLAG_NOTIFY,
)
_UART_RX = (
    bluetooth.UUID("10000002-1000-1000-1000-100000000000"),
    _FLAG_WRITE | _FLAG_WRITE_NO_RESPONSE,
)
_UART_SERVICE = (
    _UART_UUID,
    (_UART_TX, _UART_RX),
)

def advertising_payload(limited_disc=False, br_edr=False, name=None, services=None, appearance=0):
    payload = bytearray()

    def _append(adv_type, value):
        nonlocal payload
        payload += struct.pack("BB", len(value) + 1, adv_type) + value

    _append(
        _ADV_TYPE_FLAGS,
        struct.pack("B", (0x01 if limited_disc else 0x02) + (0x18 if br_edr else 0x04)),
    )

    if name:
        _append(_ADV_TYPE_NAME, name)

    if services:
        for uuid in services:
            b = bytes(uuid)
            if len(b) == 2:
                _append(_ADV_TYPE_UUID16_COMPLETE, b)
            elif len(b) == 4:
                _append(_ADV_TYPE_UUID32_COMPLETE, b)
            elif len(b) == 16:
                _append(_ADV_TYPE_UUID128_COMPLETE, b)

    # See org.bluetooth.characteristic.gap.appearance.xml
    if appearance:
        _append(_ADV_TYPE_APPEARANCE, struct.pack("<h", appearance))

    if len(payload) > _ADV_MAX_PAYLOAD:
        raise ValueError("advertising payload too large")

    return payload


def decode_field(payload, adv_type):
    i = 0
    result = []
    while i + 1 < len(payload):
        if payload[i + 1] == adv_type:
            result.append(payload[i + 2 : i + payload[i] + 1])
        i += 1 + payload[i]
    return result


def decode_name(payload):
    n = decode_field(payload, _ADV_TYPE_NAME)
    return str(n[0], "utf-8") if n else ""


def decode_services(payload):
    services = []
    for u in decode_field(payload, _ADV_TYPE_UUID16_COMPLETE):
        services.append(bluetooth.UUID(struct.unpack("<h", u)[0]))
    for u in decode_field(payload, _ADV_TYPE_UUID32_COMPLETE):
        services.append(bluetooth.UUID(struct.unpack("<d", u)[0]))
    for u in decode_field(payload, _ADV_TYPE_UUID128_COMPLETE):
        services.append(bluetooth.UUID(u))
    return services

class BLESimplePeripheral:
    def __init__(self, ble, name="dust"):
        self._ble = ble
        self._ble.active(True)
        self._ble.irq(self._irq)
        ((self._handle_tx, self._handle_rx),) = self._ble.gatts_register_services((_UART_SERVICE,))
        self._connections = set()
        self._write_callback = None
        self._payload = advertising_payload(name=name, services=[_UART_UUID])
        self._advertise()

    def _irq(self, event, data):
        # Track connections so we can send notifications.
        if event == _IRQ_CENTRAL_CONNECT:
            conn_handle, _, _ = data
            print("New connection", conn_handle)
            self._connections.add(conn_handle)
        elif event == _IRQ_CENTRAL_DISCONNECT:
            conn_handle, _, _ = data
            print("Disconnected", conn_handle)
            self._connections.remove(conn_handle)
            # Start advertising again to allow a new connection.
            self._advertise()
        elif event == _IRQ_GATTS_WRITE:
            conn_handle, value_handle = data
            value = self._ble.gatts_read(value_handle)
            if value_handle == self._handle_rx and self._write_callback:
                self._write_callback(value)

    def send(self, data):
        for conn_handle in self._connections:
            self._ble.gatts_notify(conn_handle, self._handle_tx, data)

    def is_connected(self):
        return len(self._connections) > 0

    def _advertise(self, interval_us=500000):
        print("Starting advertising")
        self._ble.gap_advertise(interval_us, adv_data=self._payload)

    def on_write(self, callback):
        self._write_callback = callback

```

이름을 바꿀 때는 길이에 주의하세요. 이 코드는 advertising 데이터가 31바이트를 넘으면 `advertising payload too large` 오류를 냅니다. 플래그 3바이트와 128비트 UUID 18바이트를 빼면, 이름에는 영문 기준 8자까지 쓸 수 있습니다.

## 2단계: 측정값을 BLE로 보내기

와이파이 모듈처럼 사용하던 코드를 BLE로 바꿨습니다. 비교할 수 있도록 와이파이용 함수는 남겨 뒀습니다. BLE에 필요한 부분은 `ble_connect()`와 `ble_main()`입니다.

```python
import utime
import rp2 
from rp2 import PIO, asm_pio
from machine import UART, Pin
import network
import time
import urequests as requests
import uasyncio
import ujson
import umqtt.simple
import ble
from ble import BLESimplePeripheral, bluetooth


dust_value = 0

mqtt_broker_ip = "###.###.###.###"
client_id = "XXX"
ssid = ''
password = ''

uart = UART(0,9600)

def send_message_mqtt(client, value):
    print("Publish Mqtt Message")
    msg = ujson.dumps({'device_id': client_id, 'value': value})
    #msg = "Device: %s, Temp: %d, Hum: %d" % (client_id,h,t)
    try:
        client.publish("pico/dust_log", msg)
    except OSError as e:
        print(e)
    
def wlan_connect():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(ssid, password)

    # Setup onboard LED
    onboard_led = Pin('LED', Pin.OUT)  # Adjust the pin number if necessary

    # Initial connection attempt
    max_attempts = 10
    attempts = 0
    connected = False  # Flag to track connection status

    while not wlan.isconnected() and attempts < max_attempts:
        onboard_led.toggle()  # Blink LED while trying to connect
        time.sleep(1)
        attempts += 1
        
    if wlan.isconnected():
        print(f"Connected to {ssid} successfully!")
        print("Network Config:", wlan.ifconfig())
        onboard_led.value(1)  # Keep LED on when connected
        connected = True
    else:
        print("Failed to connect to WiFi.")
        onboard_led.value(0)  # Turn off LED if initial connection fails
    return [wlan, connected]

def mqtt_connect():
    print("Try Mqtt Connect")
    client = umqtt.simple.MQTTClient(client_id = client_id, server = mqtt_broker_ip, port = #####)
    client.connect()
    return client


def wlan_main():
    wret = wlan_connect()
    wlan = wret[0]
    connected = wret[1]
    client = 0
    utime.sleep(3)
    try:
        client = mqtt_connect()
    except OSError as e:
        print(f"Error: %s" % e)
    print("Mqtt Connect Done")
    
    utime.sleep(1)
    
    while True:
        if uart.any():
            dust_value = uart.readline()
            if dust_value:
                try:
                    dust_value = float(dust_value.decode().strip())
                    print(dust_value)
                except ValueError:
                    print("Invalid data:", dust_value)
                
        
        if wlan.isconnected() and not connected:
            print("Reconnected to WiFi.")
            onboard_led.value(1)  # Keep LED on when connected
            print("Network Config:", wlan.ifconfig())
            connected = True
        elif not wlan.isconnected() and connected:
            print("Disconnected from WiFi.")
            connected = False

        if not connected:
            print("Wlan Not Connected")
            onboard_led.toggle()  # Blink LED if disconnected
        else:
            if client == 0:
                print("MQTT is not connected")
            else:
                send_message_mqtt(client, dust_value)
            #message = "?m=2&h=%d&t=%d" % (humidity, temperature)
            #await send_message(message)     
        utime.sleep(2)

# 여기서부터 새로 바뀐 내용입니다    

def ble_connect():
    my_ble = bluetooth.BLE()
    p = BLESimplePeripheral(my_ble)

    def on_rx(v):
        print("RX", v)

    p.on_write(on_rx)
    return p


def ble_main():
    global dust_value
    ble_conn = 0
    onboard_led = Pin('LED', Pin.OUT)  # Adjust the pin number if necessary
    try:
        ble_conn = ble_connect()
        if ble_conn != 0 and ble_conn.is_connected():
            print("Connected as BLE.")
            onboard_led.value(1)  
            conncted = True
    except Exception as e:
        print("Ble Connection Error: %s" % e)
        
    utime.sleep(1)
    connected = False
    
    while True:
        if uart.any():
            dust_value = uart.readline()
            if dust_value:
                try:
                    dust_value = float(dust_value.decode().strip())
                    print(dust_value)
                except ValueError:
                    print("Invalid data:", dust_value)
                
        
        if  ble_conn != 0 and ble_conn.is_connected() and not connected:
            print("Connected as BLE.")
            onboard_led.value(1)  # Keep LED on when connected            
            connected = True
        elif not ble_conn.is_connected() and connected:
            print("Disconnected as BLE.")
            connected = False

        if not connected:
            print("BLE Not Connected")
            onboard_led.toggle()  # Blink LED if disconnected
        else:
            # Central(스마트폰)에서 별도 계산을 하지 않을거기 때문에 여기서 먼지값을 계산해서 보냅니다            
            last_value = int((0.173 * ((dust_value / 1024.0) * 5.0 - 0.622)) * 1000)
            data = str(last_value) + ""
            print("TX", data)
            ble_conn.send(data)
            #message = "?m=2&h=%d&t=%d" % (humidity, temperature)
            #await send_message(message)     
        utime.sleep(2)

#main()
ble_main()
```

값을 보내는 곳은 `ble_conn.send(data)` 한 줄입니다. 다른 센서를 쓴다면 `last_value`를 계산하는 부분만 바꾸면 됩니다.

## 3단계: 스마트폰에서 확인하기

스마트폰에 BLE 스캐너 앱을 설치하고 "dust"를 찾아 접속하면 측정값을 확인할 수 있습니다.

![BLE 스캐너 앱에서 확인한 먼지 측정값](../images/20250408/1.png)

## 써 보니 생긴 문제: 전력을 너무 적게 써서 보조배터리가 꺼집니다

이번에도 전력을 너무 적게 사용해서 보조배터리가 거부(?)하는 문제가 발생하네요.

| 구성 | 사용 전류 |
|---|---|
| 아두이노 + 먼지센서 + 피코 W (와이파이) | 80~100mA |
| 아두이노 + 먼지센서 + 피코 W (BLE) | 60~80mA |

BLE로 바꾸면서 20mA 정도 줄었는데, 부족한 20mA를 채우려고 쓸데없이 전력을 써야 하는 아이러니한 상황이 펼쳐지고 말았네요.

실제로 결과물을 어떻게 사용했는지는 [유튜브 영상](https://www.youtube.com/shorts/PPgo98PVhnA)에서 볼 수 있습니다.

![피코 W 먼지 측정기 영상 썸네일](../images/20250408/2.png)
