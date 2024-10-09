`@startuml`

`actor Shipper`

`actor Dispatcher`

`actor Driver`

`Shipper -> LoadBoardIntegration : Post Load`

`LoadBoardIntegration -> DispatchOptimization : Filter Available Loads`

`DispatchOptimization -> RateModule : Calculate/Adjust Rate`

`Dispatcher -> RateModule : Review/Approve Rate`

`RateModule -> DispatchOptimization : Update Rate`

`DispatchOptimization -> Truck : Assign Truck`

`DispatchOptimization -> RouteOptimization : Generate Route`

`Truck -> GPSModule : Send Location Data`

`GPSModule -> TrackingModule : Update Truck Status`

`TrackingModule -> Dispatcher : Notify Status Update`

`Dispatcher -> ReturnLoadModule : Search for Return Loads`

`ReturnLoadModule -> LoadBoardIntegration : Fetch Potential Loads`

`entity Company {
    company_id : INT
    company_name : VARCHAR
    rating : DECIMAL
    address : VARCHAR
    phone : VARCHAR
    email : VARCHAR
}`

`entity Loads {
    load_id : INT
    origin_id : INT
    destination_id : INT
    company_id : INT
    truck_id : INT
    driver_id : INT
    load_weight : DECIMAL
    load_height : DECIMAL
    load_width : DECIMAL
    load_length : DECIMAL
    load_distance : DECIMAL
    load_date : DATE
    load_time : TIME
    unload_date : DATE
    unload_time : TIME
    status : VARCHAR
}`

`entity Trucks {
    truck_id : INT
    truck_type : VARCHAR
    manufacturer : VARCHAR
    length : DECIMAL
    width : DECIMAL
    height : DECIMAL
    rated_load : DECIMAL
    dead_head_load : DECIMAL
    capacity : DECIMAL
    current_location : VARCHAR
    status : VARCHAR
}`

`entity Locations {
    location_id : INT
    location_code : VARCHAR
    location_description : VARCHAR
    inbound_loads : INT
    outbound_loads : INT
}`

`Loads -up-> Company : "company_id"`

`Loads --> Locations : "origin_id, destination_id"`

`Loads --> Trucks : "truck_id"`

`Loads --> Drivers : "driver_id"`

`@enduml`