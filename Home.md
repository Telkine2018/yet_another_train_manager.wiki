## Features

* The mod Yatm (Yet another train manager) manages a network of train based on the principle of provider/consumer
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

## Demonstration base

A [base using YATM](https://drive.google.com/file/d/1cCM0B0Ngkt2F7V4YyC1lu56qN35Am_R4/view?usp=sharing)
About 3000 SPM
Use builder station, teleporter station
