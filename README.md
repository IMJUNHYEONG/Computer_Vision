# Computer Vision 강의 정리

이번 학기 컴퓨터 비전 강의 내용을 강의별로 정리한 노트입니다. 각 노트는 **0. 전체 흐름 먼저 보기**로 시작해 핵심 흐름을 먼저 잡은 뒤, 개념·수식·계산 예시를 차례로 설명합니다.

## 목차

| 강의 | 주제 |
| :-: | --- |
| 02 | [Camera Geometry(카메라 기하학)](02_Camera_Geometry/02_%EC%B9%B4%EB%A9%94%EB%9D%BC_%EA%B8%B0%ED%95%98%ED%95%99_%EC%A0%95%EB%A6%AC.md) |
| 03 | [Color Transform(색 변환)](03_Color_Transform/03_%EC%83%89_%EB%B3%80%ED%99%98_%EC%A0%95%EB%A6%AC.md) |
| 04 | [Contrast and Image Thresholding(대비와 영상 임계처리)](04_Contrast_and_Image_Thresholding/04_%EB%8C%80%EB%B9%84%EC%99%80_%EC%98%81%EC%83%81_%EC%9E%84%EA%B3%84%EC%B2%98%EB%A6%AC_%EC%A0%95%EB%A6%AC.md) |
| 05 | [Image Thresholding(영상 임계처리) - Otsu Algorithm(오쓰 알고리즘)](05_Image_Thresholding_Otsu/05_%EC%98%81%EC%83%81_%EC%9E%84%EA%B3%84%EC%B2%98%EB%A6%AC_Otsu_%EC%A0%95%EB%A6%AC.md) |
| 06 | [Image Filtering(영상 필터링) 1](06_Image_Filtering_1/06_%EC%98%81%EC%83%81_%ED%95%84%ED%84%B0%EB%A7%81_%EC%A0%95%EB%A6%AC1.md) |
| 07 | [Image Filtering(영상 필터링) 2](07_Image_Filtering_2/07_%EC%98%81%EC%83%81_%ED%95%84%ED%84%B0%EB%A7%81_%EC%A0%95%EB%A6%AC2.md) |
| 08 | [Image Subsampling(영상 서브샘플링)](08_Image_Subsampling/08_%EC%98%81%EC%83%81_%EC%84%9C%EB%B8%8C%EC%83%98%ED%94%8C%EB%A7%81_%EC%A0%95%EB%A6%AC.md) |
| 09 | [Edge Extraction(에지 검출)](09_Edge_Extraction/09_Edge_Extraction_%EC%A0%95%EB%A6%AC.md) |
| 11 | [Canny Operator(캐니 연산자)](11_Canny_Operator/11_Canny_Operator_%EC%A0%95%EB%A6%AC.md) |
| 12 | [Corner Detection(코너 검출)](12_Corner_Detection/12_Corner_Detection_%EC%A0%95%EB%A6%AC.md) |
| 13 | [Hough Transform(허프 변환)](13_Hough_Transform/13_Hough_Transform_%EC%A0%95%EB%A6%AC.md) |
| 14 | [Generalized Hough Transform(일반화 허프 변환)](14_Generalized_Hough_Transform/14_Generalized_Hough_Transform_%EC%A0%95%EB%A6%AC.md) |
| 16 | [ArUco Marker(아루코 마커)](16_ArUco_Marker/16_ArUco_Marker_%EC%A0%95%EB%A6%AC.md) |
| 17 | [Optical Flow(광류) 1 - Lucas–Kanade Method](17_Optical_Flow_1/17_Optical_Flow1_%EC%A0%95%EB%A6%AC.md) |
| 18 | [Optical Flow(광류) 2 - Iterative LK와 Pyramid LK](18_Optical_Flow_2/18_Optical_Flow2_%EC%A0%95%EB%A6%AC.md) |
| 19 | [Deep Learning based Vision(딥러닝 기반 비전) 1 - Neural Network와 CNN](19_Deep_Learning_based_Vision_1/19_Deep_Learning_based_Vision_%EC%A0%95%EB%A6%AC.md) |
| 20 | [Deep Learning based Vision(딥러닝 기반 비전) 2 - Selective Search와 R-CNN](20_Deep_Learning_based_Vision_2/20_Deep_Learning_based_Vision_%EC%A0%95%EB%A6%AC.md) |
| 21 | [Deep Learning based Vision(딥러닝 기반 비전) 3 - Fast R-CNN](21_Deep_Learning_based_Vision_3/21_Deep_Learning_based_Vision_%EC%A0%95%EB%A6%AC.md) |
| 22 | [Deep Learning based Vision(딥러닝 기반 비전) 4 - Fast R-CNN 학습과 FCN](22_Deep_Learning_based_Vision_4/22_Deep_Learning_based_Vision_%EC%A0%95%EB%A6%AC.md) |
| 23 | [Deep Learning based Vision(딥러닝 기반 비전) 5 - YOLO](23_Deep_Learning_based_Vision_5/23_Deep_Learning_based_Vision_%EC%A0%95%EB%A6%AC.md) |

## 폴더 구성

- 강의마다 폴더가 하나씩 있고, 폴더 안에 정리 노트(`.md`)와 그 노트에서 쓰는 그림 폴더가 함께 들어 있습니다.
- 수식은 GitHub의 수식 표기(인라인 `` $`...`$ ``, 블록 ` ```math `)로 작성되어 GitHub에서 바로 렌더링됩니다.
