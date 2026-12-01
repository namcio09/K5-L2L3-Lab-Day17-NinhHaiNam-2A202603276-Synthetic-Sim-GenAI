# Ảnh sinh bằng AI

- **Model / công cụ:** Stable Diffusion 1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy bằng Diffusers trên Kaggle Notebook với GPU.
- **Prompt đã dùng:** Mỗi nhóm có năm biến thể; dưới đây là prompt đã chạy:
  - **G1:**
    1. `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, realistic`
    2. `driver eye view, Vietnamese neighborhood road, child partly hidden behind a stopped bus, realistic`
    3. `dashcam photo, child emerging beside the rear of a parked bus in Vietnam, evening`
    4. `realistic dashcam view, Vietnamese street, child about to cross from behind a bus`
    5. `dashcam photo, Vietnamese street after rain, child partly obscured by a parked bus`
  - **G2:**
    1. `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
    2. `driver eye view, rainy Vietnamese city street at night, person crossing, headlights on wet asphalt`
    3. `realistic dashcam photo, pedestrian crossing a road in heavy nighttime rain in Hanoi`
    4. `Vietnamese road at night, rain, pedestrian partly obscured by a bus while crossing`
    5. `dashcam view, wet Hanoi intersection at night, pedestrians crossing, bus and cars`
  - **G3:**
    1. `dashcam photo, narrow Vietnamese alley in daytime, parked cars and people walking`
    2. `driver eye view in a small Hanoi alley, pedestrians walking between parked cars`
    3. `dashcam view, narrow residential alley in Vietnam, parked van and people, daylight`
    4. `realistic Vietnamese alley, pedestrians passing parked cars, seen from a car dashboard camera`
    5. `dashcam photo, narrow Vietnamese lane in daylight, pedestrians and parked vehicles`
  - **G4:**
    1. `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
    2. `driver eye view, foggy road in Vietnam, pedestrian near a bus, headlights through fog`
    3. `realistic dashcam photo, Vietnamese road with strong low sun glare, bus and person crossing`
    4. `Vietnamese street at dawn, dense mist, pedestrian near parked vehicles, dashcam view`
    5. `dashcam view on a foggy Vietnamese road, car following a bus, person near roadside`
  - **G5:**
    1. `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
    2. `driver eye view, busy Hanoi intersection during rush hour, bus and pedestrians`
    3. `realistic dashcam photo, congested Vietnamese street, cars and bus surrounded by pedestrians`
    4. `Vietnamese city road at rush hour, pedestrians crossing between slow cars, dashcam view`
    5. `dashcam photo, crowded urban street in Vietnam, cars, bus and pedestrians`
- **Số ảnh sinh ra:** 25. **Số ảnh giữ lại:** 25 (5 ảnh mỗi nhóm).
- **Lỗi thường gặp ở ảnh AI:** Một số ảnh chưa thể hiện đúng tình huống trong prompt: có cảnh ngõ hoặc đường sương mù vắng người, và nhóm G1 không phải ảnh nào cũng có trẻ em ló ra từ sau xe buýt. Ở cảnh đông xe, phương tiện và người ở xa khá nhỏ; biển hiệu có chữ khó đọc, một số chi tiết xe/người bị nhòe hoặc sắp xếp chưa tự nhiên. Ở nhóm G5 có nhiều xe máy và ô tô ở xa đứng sát nhau nên việc phân biệt lớp khó hơn; những xe quá nhỏ hoặc không nhận ra chắc chắn cần được bỏ qua.
- **So với ảnh CARLA:** Ảnh AI có nhiều kiểu phố và thời tiết hơn, nhưng nội dung đôi lúc không khớp prompt và chi tiết không ổn định. Ảnh CARLA có hình học và nhãn mô phỏng nhất quán hơn, nhưng các cảnh trong lô review khá giống nhau và mưa chưa hiện rõ. Với ảnh AI, box phải vẽ thủ công nên cần kiểm tra kỹ vật thể nhỏ và bị che.
