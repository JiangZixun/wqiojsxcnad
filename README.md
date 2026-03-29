# ICML 2026 Rebuttal
Figure A:

![FigureA](./assets/FigureA.png)

Figure B:

![FigureB](./assets/FigureB.png)

Table A:

| Fusion Scheme           | MSE       | MAE       | PSNR       | SSIM       | FVD        |
| ----------------------- | --------- | --------- | ---------- | ---------- | ---------- |
| none                    | 45.20     | 3.319     | 24.370     | 0.6991     | 117.74     |
| stage_specific          | 44.55     | **3.296** | 24.420     | **0.7011** | 130.44     |
| reversed_stage_specific | **43.76** | 3.312     | **24.467** | 0.6817     | 129.52     |
| all_early               | 45.88     | 3.317     | 24.206     | 0.6751     | 119.81     |
| all_mid                 | 45.28     | 3.326     | 24.305     | 0.6785     | **111.20** |
| all_late                | 44.34     | 3.302     | 24.375     | 0.6801     | 120.51     |
| all_stages              | 44.41     | 3.326     | 24.352     | 0.6793     | 121.60     |

