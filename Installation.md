# 1. Tuist 의존성 설치
- 모듈간의 의존성 관리를 위해 Tuist의 [Dependency](https://docs.tuist.io/guides/dependencies/) 기능을 사용하고 있습니다.
- 해당 커맨드는 프로젝트 최초 설치 혹은 모듈의 추가/삭제가 이루어진 경우에만 진행하면 됩니다.
```shell
$ ./.tuist-bin/tuist fetch
```

# 2. Bundle, Git lfs 설치
- 1과 마찬가지로 최초 설치시에만 사용합니다.
- 프로젝트의 버전관리와 NaverMap를 설치하기 위해 사용하는 도구입니다.
```shell
$ gem install bundler:2.3.26
$ bundle install
$ brew install git-lfs
```

# 3. Tuist 프로젝트 생성
- Tuist를 사용해 워크 스페이스를 생성합니다.
- makefile 파일에 스크립트를 작성해두었습니다.
```shell
$ sh makefile
```