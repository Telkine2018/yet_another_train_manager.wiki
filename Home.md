## Features

* The mod Yatm (Yet another train manager) manages a network of train based on the principle of provider/requester
* Combined pickup with the same train (option in requester stations)
* Combined drop off with the same train using buffer station
* Filter train at each station depending on train composition
* Use last factorio train API to compute travel distance (with internal caching). No need to set different networks for unconnected rail parts.
* Native support for Space Exploration elevator
* Builder station to automatically add / remove train
* Endgame teleport station

## General behavior

Some stations publish the items/fluids they produce. 
Some other stations request some items/fluids. 
A station can request some items/fluids and provide others.
Yatm pick trains from a pool of depot to transport the item/fluid from the producer station to the provider station.

## Combinator

YATM adds a new type of combinator which must be put near a trainstop (2 tiles).

A YATM combinator may work in different modes:

1. **Depot**: a station that keep a train not involved in a delivery
1. **Provider**: a station that provides some items or/and some fluids to other stations of the network
1. **Requester**: a station that requests some items/fluids from the network
1. **Provider & Requester**: a station that provides some items/fluids to the network and also requests other items/fluids 
1. **Buffer**: a station that holds a train which can request its contents from the network and performs multiple deliveries aferward. Acts as a provider  for requester station.
1. **Refueler**: a station that can automatically refuel locomotives when they becomes low in fuel.
1. **Builder**: a station that can build / dismantle train depending on the need of the network. You have to provide all the items and fuel necessary to build the train in a chest near the Yatm combinator (1 tile).
1. **Feeder**: A provider station that contains a single train that has to be filled by the player. The content of the train is made available to the network.
1. **Teleporter**: A end game station that can teleport a train to another teleport station. Each teleport station has range (default 300 tiles). Any train starting from a start station can automatically use a teleport station in range to another destination teleport station in range of the destination station.

Each mode has its own set of parameters.


## Simple setup

1. Place a trainstop with a Yatn combinator near. Select **depot** mode for combinator. Add a train and route it to station.

2. Place a trainstop with a Yatn combinator in mode **provider**. Connect the container with provided items to the input of the combinator with a **RED ** wire. Place some inserter to load items into trains (for automatic train layout).

3. Place a trainstop with a Yatn combinator in mode **requester**. Place some inserter to unload items from trains. In the parameter dialog, select the request item(s), the quantity to request and the minimum quantity for a delivery.

This should work. When hovering the mouse over a combinator, you can see the state of the trains and deliveries.

## Layouts

Each station has a train layout that list the trains that are allowed at this station. There are two kinds of layout:

* Generic layout can have only 3 different elements, locomotive, cargo wagon, fluid wagon. Any train entity matching the type of the element will be accepted

* Specific layout contains exact train element class.

Yatn try to find a default layout from the inserter/pump/loader connected to the station. This configuration can be changed in the configuration dialog. Clearing the configuration restores the default layout.

## Combinator configuration

The configuration of a combinator can be done either by the configuration dialog or by signals (signals overrides configuration dialog). Specific signal are defined most of the parameters of the combinator.

Any signals from the **RED** wire with a negative will be recognized as additional request.

Any signals from the **GREEN** wire with a negative value will be recognized as threshold definition. If the checkbox **"Use green signal for priority"** is checked, the values are recognized as a priority value by product.

## Combinator output

During a load/unload session, the combinator output the invert value of the content of the train after the session.

So to test the end of the loading of an item/fluid:

`(output of the combinator) + (content of the train)  < 0`

to test the unloading of an item/fluid:

`(output of the combinator) + (content of the train)  > 0`

This will work even for partial loading and unloading.

For station that can provide/request item/fluid, there is a signal to contains the type of operation (1 loading , 2 unloading)

## Combinator colors

1. Black: not connected
1. Grey: provider, nothing provided
1. Green: provider idle
1. Yellow: delivery ongoing
1. Orange: requester idle
1. Red: requester, missing item/fluid
1. Blue: depot, train assigned
1. Cyan: depot, free
1. Pink: inactive station

## Buffer station

A buffer station acts as a request station and a provider station at the same time. A train is hired from a depot and the request are processed. Then the content of the train is dispatched to other requester station. The stations should be properly setup to handle partial deliveries.

A train can be locked to the depot. Otherwise if a train is scheduled to be empty after a delivery, it will be released to the depot. A new train is hired for the station.

## Refueler station

If present, train low in fuel will be redirected to a refueler station. Otherwise it will be stuck to its depot.

## Builder station

A builder station is a kind of depot station that can add / remove train depending on the need of the network. The train layout is done in the configuration of the station. A chest with the items (included fuel) required to build the train should be placed need the Yatn combinator. When building a train, the items are removed from the chest. When removing a train, the items are put back to the chest. A builder station cannot remove more train than added.

To have a functional station, don't forget to put a signal at the entrance of the station and leave a straight rail long enough for a single carriage behind it.

## Feeder station

A feeder station is a kind of provider station where the provider content is the content of the train.

## Teleporter station

An end-game station that can teleport train. When there is journey from a source station to a destination, Yatn check the existence of a teleport station in the range of the source station, and another teleport station in the range of the destination station. In this case, the train is sent to first teleport station, is teleported to the second teleport station and then route to the destination station.

A teleport event cost 1GJ of energy. A teleport can draw up to 200MW from the power grid.

A teleporter station output a signal contains the count of trains using the station. May be used for control flow.

It mays happen that teleportation fails (rarely). The train is destroyed.

Teleportation cannot take place if there is not a route from the source station to the target station.

## Train limit

Train limit will work properly with Yatn only if the station name is unique for a network. If a train limit is set for a station and the limit is reached, the train is routed to the nearest depot and will wait until the station become available.

## Disable signal

A station can be disabled either by configuration or by signal. A disabled station proceed all current operations (delivery, teleport, ...) but does not initiate new ones. When copying a station, it is disabled.

## Precise loading

It is possible to use a transfer controller in order to have a precise control of the loading process.

1. Place a transfer controller near each wagon site 
1. On the first controller, select this option "Direct connection to YATN"
1. If necessary, connect the output of the transfer controller to set the filter of the loading filtered inserters

Actions:

- Analyze current delivery and set filters on each wagon
- Output missing items to the filtered inserters

## Basic station setup blueprints

`0eNrtXEuP2zYQ/iuBjoW9EUnRsozkUuTeIOitKAzZ4tpEZMmV6G2MwP+9pGTFsiTaM5ZW2wa9ZKPXR86DHM43A393VvFB7DOZqOUqTb86i++XO7mz+KN2aZ7JdZqUt3O5ScLY3FPHvXAWjlRi50ycJNyZK5WFMpnmKt07p4kjk0h8cxbkNOn48EVm6qDv/Pi2fGP6qfYlPf05cUSipJKiHL+4OC6Tw24lMg3dNfLE2ae5/iRNzHBmAmziHPUfj2voSGZiXT6cTRwtmMrSeLkS2/BFppn5IhNhtHzO0t2yAHUWKjuISTnC0oywF9ESLM/vzkmPmquwHNNxjDYaYtAfHx3DWCXTSLzItegQxD8L4j3BRAkzqbY7oeR6qR9HBVZuHuTCXJubembGyFRDp3uRVdP87UsxbxVuivdlVL4ik1CP+CIqpegBhbFwh1Dsogmjus1WTfWfuEMqcpbKv5aJdoB6YFAGB+VgUA4HnYFBfTioDwYN4KBzKChFGCoAgyIMRVwwKsJShIBREaYiFIyKsBUBryqGMBYBLytmtZbeqYtYsKiFjokThyuhd0nnk9in6l21C06cF5Hl5YdzjRVQfz4LXOZ6l73fNfN8syj0+RWjEAFt3bnQ+7NKqxj0HMa52W9fITbp0ZNyMsVWT8w/m0yIpC6rCQBGgrXM1gepimutGExsg4YBdt9hGToMsCFjC4eDcnQYYEPGlgAO6qPDABsytiAMFaCjABs0tiAshYgtCFPBYwtD2KoWW+4cQ/kTr52o+x08Ge08eHZtSpmIWlsS13vQxKH2PasmaHHtXe9hpNzD6udcM6PmOfd8bVAiEYfHYl+L0/VXs93GqUmaaHUapqfbIfaim+k63a00tNJKa2t5bjvsU6TOn2WWK3hUEOF6a8Jfy1RTcm2qX/Sn6UHtD2jw3mHnpsnnxqZdNqhvxkLE0/VW5KpjKboX/37iCGdkTd9q+N7MNrEZcGLkwYnxxkwosc2kHgXC9dfps4yVyKYyyUWm/3NzTt6TbTuotLJLI7FMn5c1LyIoV5g3BaE2QeZoQdwxBfHv7EtWuQKgq7DHXIU2nZZ6lplQF61hNqKGKW0Kwm2CEKBK6YOrL4DuA5SiVUrHVKnbFMS3CcKAKuUPeqnVKT3gwN6DA7OmCgLbTDjalt5b2pJanXKGFoSPKUi5rG/TD5+z9EVGIkMxEORNGYgvr8dA0OCnZSC+iL8OesFrnQxBRTDyClQEBBRNRUBA0VQEBBRNRUBA0VQEBBRNRUBA0VQEBBRPRYBQ0VQECBVNRYBQ8VQEY/2pCLcXFTHDUhF+B/fgdtTYyj2t3PjPWjHh5r3M0mS6j0NlFBPu0kMhhAbcZiLfpnFUbHnlg+Uhkfqp862I4U7tpcYTE2pKHoOd7pUKkAkio+PnVfqc05MMuEyfoU79M3DOPcPSEsiZ3KMl+HBkgDumrVuHgWZKPRw3wEaUq3009wYjA3Ce0yYD+HBkAB3TVbymb8wHIwOQi5GDE0iKzaGRxuWQ5B2Z8I2xPEC5PzLjHsMHW9wlg1AHIBID6YNBN4t6O4f+kVqhkmj6LyrjP5p+s2HTb/6fbQCgver/d07ys0o7g/e2Me/6XP/hA+Zc3wwdzDXu0Kkf1q4tYhICw7Tdq016uFqkd7szLxJrQ4uB6pBtw1jqkGfQB4uQpZdczFUaqupSNBe7fZgVU104Hx+pQOpN66i2MtmU2PujnqnJkIpVJRMNVq6qPkvjnultxLmHTQW4i4r5tzMB24kAnSrhZtVcYbaz2ezx1LPtvN7rRvtmHmo75fVIsUaXqZnRMljJco49UeO8p3WgtmX8weMpypurmljJAxebAuK02zy0Etuh9YpeRCbVo6s3AFMF6CQMp167Ohk2B0AO3KrlWjsOeqRVoxuWwMkt/niWO75YHoQ7BNW0OKQT0McWtUCoc2xVC4QaYMtaEFTqYutaIFSCLWyBUCm2sgVCZdjSFgjVw5a2QKgcW9oCoc5weVI1Ye/t8yTyX8mT7vVyGi9opcRdtvLR7bUB0lw/a3ttk3W4ZxJmtcG8R372+o1CrHk0YFYiOUDnu6gmMtY8ezHbIYW5aD4A187WYoJhy42RHmnrCD1hLardh6WqjPZIYkZw4RYXaaNKGEOnhTgXbmbdzEZwMK9H2j2CSlttwlaVcjSPgVNps7WUWlU6QyeluJlYB/Z75Ewj2NJqunmPFHaEeTfJQmbdnwI0K4CzfIviY4ju2vePlQjZ4CXCYcp1pNZY9n+5rqkd76ryPGi5bg5pw7tVVrsqm60OMjZp1vNBxMuzF2emWqam5pYWrXpjsw+Vdt7i7P2RvFt/pLWHl2dxqvOK1HTomZfCbJNO/w43aVK8Xu5D7Sa+8+fFjCrwMnuqSnV+rx/RqFo2+ZDNxQQOytFt0HzI5mIOB/XRbdB8wOZigjBUgG6D5oM2FyMshWguRpgK8RsaVlvdDl2/lqsbFa+8Lsxp8TtKE6dc9csqFN3AO/0DBzTD3g==`

## Demonstration base

A [base using YATM](https://drive.google.com/file/d/1cCM0B0Ngkt2F7V4YyC1lu56qN35Am_R4/view?usp=sharing)
About 3000 SPM
Use builder station, teleporter station
