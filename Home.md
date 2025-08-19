#  Welcome to the altotech-backend wiki!
They are 2 fake sensors and several processes.
1. IAQ sensor aka `iaq_publisher.py`
1. LifeBeing sensor aka `life_being_publisher.py`
1. Event Streaming Bus aka `esb_subscriber.py`
1. Django server
1. Postgres with TimescaleDB enabled
1. Claude Desktop

<img width="624" height="310" alt="Snipaste_2025-08-19_10-54-49" src="https://github.com/user-attachments/assets/6e3231ff-5800-4ebc-a97e-598add5129b0" />


[Flowchart and Sequence diagram]<br>
# **Flowchart IAQ sensor and LifeBeing sensor publish to ESB**<br>
<img width="328" height="280" alt="sensor-flow-chart" src="https://github.com/user-attachments/assets/5126d3cc-b49e-45fc-898a-a6e4fdc34528" />
<img width="561" height="385" alt="sensor-to-esb" src="https://github.com/user-attachments/assets/408e941b-889e-4478-91c5-9f0fce4e4c42" />



#  **ESB save to Database logger**<br>
<img width="529" height="315" alt="ESB-to-DB" src="https://github.com/user-attachments/assets/d3fc7fff-cc88-4fc7-946d-4b689a0f69ea" />
<img width="651" height="374" alt="ESB-to-timescaledb" src="https://github.com/user-attachments/assets/796b2b13-9939-41fd-9fc7-907cf90fe2a5" />

#  **Claude MCP connected to Django**<br>
<img width="833" height="291" alt="claude-desktop" src="https://github.com/user-attachments/assets/90b5c5d4-8b49-486d-94d6-c010a26c1597" />
<img width="356" height="385" alt="claude-django" src="https://github.com/user-attachments/assets/48a233b0-d4cf-43b9-ab00-d0af9f5b9960" />

# **[API & Technical Doc]**<br>
Explain APIs and technicalities


- `/api/hotels/` list all hotels and provide search filter capability over field `name`
1. Inheritance `ListModelMixin` and `GenericViewSet` make it accept only GET and response in list. It is **read-only** API endpoint.
1. `serializer_class = HotelSerializer` convert Hotel model to/from JSON it exposes `name`, `created_at`, and `updated_at`.
1. `created_at` and `updated_at` are read-only fields.
1. It query from all `Hotel` objects from the database.
1. Search functionality. Use DRF built-in `SearchFilter`. Query parameter `?search=hotel_name`


- `/api/hotels/<int:hotel_id>/floors/` list the floor from given `hotel_id` and provide search filer over `floor_name`, and `floor_number`
1. Inheritance `ListModelMixin` and `GenericViewSet` make it accept only GET and response in list. It is **read-only** API endpoint.
1. Uses `HotelFloorSerializer` which exposes `hotel`, `floor_number`, and `floor_name` fields
1. Implements Django REST framework's search filter on floor names and numbers
1. Retrieves `hotel_id` from URL `kwargs` (likely from a nested route like `/api/hotels/{hotel_id}/floors/`)
1. Returns only floors belonging to the specified hotel
1. Leverages the foreign key relationship between `HotelFloor` and `Hotel` models


- `/api/floors/<int:floor_id>/rooms/` list the room from given `floor_id` and provide search filter over `room_name`, and `room_number`
The `RoomViewSet` follows the same pattern as `FloorViewSet`:
1. `mixins.ListModelMixin`: Provides only the list() method for GET requests
1. `GenericViewSet`: Base viewset without default actions
1. This means the viewset is read-only and only supports listing rooms.
1. Serializer: Uses RoomSerializer which exposes hotel, floor, room_number, and room_name fields
1. Search Capability: Implements search filtering on both room name and room number
1. No Static Queryset: Like FloorViewSet, it uses dynamic queryset generation

- `/api/rooms/<int:room_id>/data/` list the IoT data from given `room_id`
1. Inherit from `AbstractIoTViewSets`
1. DRY Principle: Common configuration shared across all IoT viewsets
1. Consistent API: All IoT endpoints use the same serializer and base behavior
1. Read-Only Design: Only supports listing data (no create/update/delete operations)
1. It overrides the default `queryset` by given `room_id`


- `/api/rooms/<int:room_id>/data/life_being/` list `life_being` sensor data from given `room_id`
1. Inherit from `AbstractIoTViewSets`
1. This is `read-only` endpoint
1. It overrides the default `queryset` by given `room_id`.


- `/api/rooms/<int:room_id>/data/iaq/` list `iaq` sensor data from given `room_id`
1. Inherit from `AbstractIoTViewSets`
1. This is `read-only` endpoint
1. It overrides the default `queryset` by given `room_id`.


- `/api/hotels/<int:hotel_id>/energy-summary/` get the energy summary in `json` or `CSV` file.
1. Support only 1 subsystem at a time(single data column)
1. support `json` and `CSV` file output. Claude does not support CSV file response.
1. Function-Based View: It uses `@api_view` decorator
1. `hotel_id` for future implementation
1. GET-only endpoint
1. They are 5 query parameters
   ```python
   resolution = request.GET.get('resolution')  # '1hour', '1day', '1month'
   subsystem = request.GET.get('subsystem')    # 'ac', 'lighting', 'plug_load'
   start_time = request.GET.get('start_time')  # ISO datetime string
   end_time = request.GET.get('end_time')      # ISO datetime string
   as_csv = request.GET.get('file_format') == 'csv'  # Boolean flag
   ```
1. To get CSV file. Use `?file_format=csv`


#  [ER Diagram]
<img width="1686" height="1142" alt="my_diagram" src="https://github.com/user-attachments/assets/d47175e2-fd13-4c74-bc76-a80408b72539" />

#  [Reasoning]
1. Use Django because it is full feature and ready-made of make stuff for example admin page, DRF, django_filters, ORM.
1. I decided to use Postgres with TimescaleDB enable instead of Supabase here because I am familiar with local development. However, switch to Supabase is easy. Only change the credential then it is ready to go.
1. Claude Desktop + MCP rather than gradio because I don't need to make any UI. Claude desktop is ready made for me.

#  [Demo]
https://www.youtube.com/watch?v=f6ee5cMNcSA