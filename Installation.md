# 1. Bundle, Git lfs 설치
- 1과 마찬가지로 최초 설치시에만 사용합니다.
- 프로젝트의 버전관리와 NaverMap를 설치하기 위해 사용하는 도구입니다.
```shell
$ gem install bundler:3.3.26
$ bundle install
$ brew install git-lfs
```

# 2. Tuist 프로젝트 생성
- Tuist를 사용해 워크 스페이스를 생성합니다.
- makefile 파일에 스크립트를 작성해두었습니다.
```shell
# 프로젝트 생성
$ make project

# 프로젝트 편집
$ make edit

# 프로젝트 정리
$ make clean
```