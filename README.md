# House-AR

House-AR is a web-based Augmented Reality (AR) and Virtual Reality (VR) platform that allows users to **preview paint colors on their house before actually painting**. It uses live camera input and real-time rendering to overlay colors or textures on detected walls.

## Features (Phase 1 MVP)

- Real-time camera preview of house walls.
- User-selectable colors and textures for different wall regions.
- Manual polygon/brush masking for precise area selection.
- Export or save painted previews for reference.

## Future Roadmap

- Automatic wall segmentation using ML models (DeepLabV3+, U-Net).
- Multi-zone color preview (front wall, side walls, trims).
- Extension to clothing try-on and virtual fitting rooms.
- AI-based color suggestions and style recommendations.
- Mobile-friendly WebAR integration.

## Tech Stack

- **Frontend:** React.js, Three.js (3D rendering), WebXR/WebAR API, TailwindCSS
- **Backend:** Node.js (Express) or FastAPI (Python) for model inference and project storage
- **ML / AR:** OpenCV.js for edge detection, optional PyTorch segmentation models
- **Storage:** PostgreSQL or MongoDB, AWS S3 for images
- **CI/CD:** GitHub Actions, Husky, Prettier for code quality

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/venkatasaidasari21/house-ar.git
   cd house-ar
   ```

2. Install repository tooling:

   ```bash
   npm install
   ```

3. Check formatting:
   ```bash
   npm test
   ```

## Repository layout

- `frontend/` - planned React and WebXR client
- `backend/` - planned API and project storage service
- `ml/` - planned wall-segmentation and inference components
- `.github/workflows/ci.yml` - basic formatting CI

## Current status

The repository contains the project roadmap and directory structure. Core frontend, backend, and ML implementation have not been committed yet.
