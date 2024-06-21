# Setup Unity

* **Download unity hub: [Link](https://unity.com/download)**
* **Install Unity Editor 2022.3.20**
  
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/4bdd3fc3-a16c-42c4-8d3c-d9f30636990e)
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/24b0631e-3007-4dc2-8054-ae7dd428281f)
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/9e9a4f65-9f4c-4138-acbf-59a40cfb3ac2)
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/7c09d786-4644-4a77-ac64-19ff60817e24)


# Setup Git Desktop
* **Download Git Desktop: [Link](https://desktop.github.com/)**
* **Cài đặt như các app thông thường**
* **Add account github**


     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/1ac1d04f-0907-4885-b0b6-9edc665a7923)
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/f5ab95e8-1b7c-4d69-b890-bdef38aa65a3)



# Clone source project: 
* **Link repo: https://github.com/NotaVN/seat_away.git**
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/e7aefa99-ce04-4b71-a456-4f5fed347fee)
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/d0f517e8-9a5f-49a4-be38-1b9e81f01a15)


* Đợi tiến trình clone xong -> switch sang branch Developer
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/ad4b0ec8-6fb2-4edc-91b3-d431017de012)

# Open Project:
* Mở unity hub, add folder project vừa clone từ step trước
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/5558a322-67b7-4f93-a111-166737073aac)
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/b5e4fe0d-f1c3-4c97-90d3-1d819c9ca607)
* Đợi quá trình load project

# Generate Map Tool:
> Mô tả: Tool này có chức năng tạo ra các seedID -> Save lại vào file json. Các seedID sẽ được lưu và phân loại theo từng pool, mỗi pool được phân loại theo Map Shape, Map Theme, Map Rarity. VD: Pool A1_YellowBus_White. Trong mỗi pool sẽ có n seedID. Khi vào Land or Ranking Mode, sẽ đọc xem màn chơi đó có Map Shape, Map Theme, Map Rarity là gì, sau đó lấy random seedID của pool tương ứng.
* Mở scene "GenerateMapTool" tại path: Assets/Scenes/GenerateMapTool
* Open tool window 
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/acf0f915-511a-46c1-9ff4-5b066ca2c0ea)
* Play Game
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/0b774d3a-7fb9-4382-b99c-9fab7626dfec)
* Tại window GenerateMapTool, cấu hình các thông số của map, sau đó nhấn button Generate Map 
     
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/c5cbe49d-a57e-41aa-94c4-3387f1d0fef2)

* Quay lại cửa sổ game sẽ thấy map được generate ra với cùng các thông số vừa nhập
* Chơi thử lại map này để đảm bảo map có win được không
* Sau khi đảm bảo map có thể win thì nhấn button "Save To Map Seeds ID" để lưu seed này vào pool. Ví dụ như trên ảnh sẽ lưu seedID này vào pool A1_YellowBus_White
* Lặp lại quá trình trên để tạo các seedID cho các pool khác
* Ảnh dưới là file json lưu các seedID, Pool A1_YellowBus_White có 10 seedID, 1 trong các seedID sẽ có nội dung như dưới
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/40504616-617e-49fc-980b-efd497adf470)
     ![image](https://github.com/namnp243/seat_away_document/assets/170741700/9070ca11-a49a-42aa-bda8-13afba3ebfc8)


# Map Seeds Tool


