## Docker Images

To speed up the pipeline we use pre-built Docker images with all of the project's requirements. This removes the need to install them on every run.

### Directory Structure

```
.docker/
├── python/
│   └── Dockerfile    # Python environment for testing
└── cpp/
    └── Dockerfile    # C++ environment for testing
```

### Building and Pushing Images

1. Build images:

```bash
# Python image
cd sempro
docker build -f .docker/python/Dockerfile -t gitlab.informatik.hu-berlin.de:4567/axkoro/sempro:python .

# C++ image
cd sempro
docker build -f .docker/python/Dockerfile -t gitlab.informatik.hu-berlin.de:4567/axkoro/sempro:cpp .
```

2. Push to registry:

```bash
docker login gitlab.informatik.hu-berlin.de:4567

docker push gitlab.informatik.hu-berlin.de:4567/axkoro/sempro:python
docker push gitlab.informatik.hu-berlin.de:4567/axkoro/sempro:cpp
```

### Using in .gitlab-ci.yml

```yaml
python_test:
  image: gitlab.informatik.hu-berlin.de:4567/axkoro/sempro:python

cpp_test:
  image: gitlab.informatik.hu-berlin.de:4567/axkoro/sempro:cpp
```

### Managing Images

- View images in GitLab: Packages & Registries \> Container Registry
- Delete images: Use trash can icon in web interface
- Rename image: `docker tag old-name:tag new-name:tag`

Remember to rebuild images when dependencies change.