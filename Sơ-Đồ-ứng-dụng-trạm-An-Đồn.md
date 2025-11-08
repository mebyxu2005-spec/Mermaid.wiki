# Chuyển cáp ứng cứu Tuyến BB330G ADN-HIN
**Ngày cập nhật gần nhất:** 06/11/2025

```mermaid
graph TD;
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
```
```mermaid
sequenceDiagram
BTLTT -> Trạm 2T9: Cáp BTLTT


Trạm 2T9 -> MX hàn rẽ cáp 48FO tại TMY: Sợi(31,32)/Cáp 48FO


Trạm 2T9 ->> MX hàn rẽ cáp 48FO tại TMY:Độ dài cáp 48FO: 68,2 Km


MX hàn rẽ cáp 48FO tại TMY -> MX hàn rẽ cáp 24FO tại TMY: Hàn rẽ sợi (31,32)/Cáp 48FO đoạn 2T9-TMY sang sợi (13,14)/Cáp 24FO đoạn TMY-PSN


MX hàn rẽ cáp 24FO tại TMY -> Trạm PSN: Sợi (13,14)/Cáp 24FO đoạn TMY-PSN


MX hàn rẽ cáp 24FO tại TMY ->> Trạm PSN: Độ dài cáp 24FO: 65 Km
```
```mermaid
---
title: Chuyển port OAM
---
graph LR
    %% Nodes
    subgraph MRSE3A["AĐN1.MRSE3A"]
        direction TB
        MRSE3A_SW1["SW1\n(AĐN1.MRSE3A.SW1)"]
        MRSE3A_SW2["SW2\n(AĐN1.MRSE3A.SW2)"]
        O_E_1["O-E Converter-1-K"]
        O_E_2["O-E Converter-2-L"]
    end


    subgraph GPB["GPB Frame / Patch"]
        GPB4["GPB4\n(MAIN4 PORT50)"]
        GPB25["GPB25\n(MAIN25 PORT53)"]
    end


    subgraph MCE["MCE Sites"]
        MCE3["AĐN1.MCE3\n(3/1/0)\nODF5/15 (01,02)"]
        MCE4["AĐN1.MCE4\n(3/1/0)\nODF5/16 (01,02)"]
    end


    SVDB["SW mới / IMS3.1\n(SVĐ1213)"]
    Note["Ghi chú:\n- cũ = link giải phóng\n- mới = link đấu tới SW1/SW2"]
    %% Hiện trạng cũ (dashed) : MRSE3A -> O-E -> MCE
    O_E_2 -.->|cũ GE → MCE4\nthrough ODF mapping| MCE4
    O_E_1 -.->|cũ GE → MCE3\nthrough ODF mapping| MCE3


    %% GPB -> O-E hiện tại dashed
    GPB25 -.->|cũ to O-E Converter-2-L| O_E_2
    GPB4  -.->|cũ to O-E Converter-1-K| O_E_1


    %% Liên kết mới (solid): GPB -> SW ports
    GPB25 -->|mới MAIN25:PORT53 → SW2.PORT1| MRSE3A_SW2
    GPB4  -->|mới MAIN4:PORT50 → SW1.PORT1| MRSE3A_SW1


    %% Giám sát OAM sẽ chuyển lên SW mới (IMS3.1)
    MRSE3A_SW1 -->|OAM monitoring| SVDB
    MRSE3A_SW2 -->|OAM monitoring| SVDB


    classDef oldLink stroke-dasharray: 5,5;
    class O_E_2,O_E_1,GPB25,GPB4 oldLink;
```

```mermaid
---
title: Tối ưu IP port tại ĐNG 
---
graph LR
    %% Các node chính
    DNGP1["DNG.P1"]
    DNGP2["DNG.P2"]
    ASBR1["DNG.ASBR1"]
    ASBR2["DNG.ASBR2"]
    HCMP1["HCM.P1"]
    HCMP2["HCM.P2"]

    DNGP1 -.- |giải phóng 1| HCMP1
    DNGP2 -.- |giải phóng 3| HCMP2
    DNGP2 -.- |giải phóng 1| ASBR1
    ASBR2 -- đấu tăng 3 --> HCMP2
    ASBR1 -- đấu tăng 1 -->HCMP1


```