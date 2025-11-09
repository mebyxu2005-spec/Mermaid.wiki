
# Chọn thành phần cho chủ đề (theme)
https://mermaid.js.org/config/theming.html#theme-variables

%%{init: { 'logLevel': 'debug', 'theme': 'base' } }%%

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base' } }%%
graph LR
A-->B
```
theme: 'neutral'

```mermaid
---
config:
  theme: 'neutral'
  securityLevel: 'loose'
---
 
graph TD
    A[Party] -->|Get money| B(Go shopping!!)
    
```
%%{init: { "theme": "forest" } }%%
```mermaid
%%{init: { "theme": "forest" } }%%
graph TD
A(Forest) --> B[/Another/]
A --> C[End]
  subgraph section
  B
  C
  end

```    

config:
  theme: 'base'
  themeVariables:
    primaryColor: '#BB2528'
    primaryTextColor: '#fff'
    primaryBorderColor: '#7C0000'
    lineColor: '#F8B229'
    secondaryColor: '#006100'
    tertiaryColor: '#fff'

```mermaid
---
config:
  theme: 'base'
  themeVariables:
    primaryColor: '#BB2528'
    primaryTextColor: '#fff'
    primaryBorderColor: '#7C0000'
    lineColor: '#F8B229'
    secondaryColor: '#006100'
    tertiaryColor: '#fff'
---
        graph TD
          A[Christmas] -->|Get money| B(Go shopping)
          B --> C{Let me think}
          B --> G[/Another/]
          C ==>|One| D[Laptop]
          C -->|Two| E[iPhone]
          C -->|Three| F[fa:fa-car Car]
          subgraph section
            C
            D
            E
            F
            G
          end

```
