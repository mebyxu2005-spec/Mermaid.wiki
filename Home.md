# Sơ Đồ Chuyển Cáp Ứng Cứu - Tuyến BB330G
**Ngày cập nhật gần nhất:** 06/11/2025

```mermaid
Flowchart LR
    %% Hệ thống BB330G ADN1-HIN
   
    subgraph BB330G ADN1-HIN
        %% Xoay ngang biểu đồ
        direction LR


        %% PA chính
        ADN1--- |7,8/96FO#1| 2T9
        2T9--- |27,28/48FO| TMY
        TMY--- |15,16/24FO| HIN        
       
        %% Tạo màu cho line
        linkStyle 0,1,2 stroke-width:7px,stroke:red


        %% Dự phòng Ưu tiên 1
        ADN1=== |3,4/ODF1-14 + 31,32/VNPT ĐNG| Túy_Loan
        Túy_Loan ===== |7,16/VNPT QNM| HIN


        %% Tạo màu cho line
        linkStyle 3,4 stroke-width:5px,stroke:green
     
       %% Dự phòng Ưu tiên 2
        ADN1-.- |15,16/96FO| HIN
        %% Tạo màu cho line
        linkStyle 5 stroke-width:5px,stroke: blue
    end