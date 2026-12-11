# Changelog

## [0.4.1](https://github.com/scalar/galaxy-node/compare/v0.4.0...v0.4.1) (2026-12-11)


### Chores

* **api:** regenerate SDK ([a26d87f](https://github.com/scalar/galaxy-node/commit/a26d87fe884d252a0d3c5635f6b0d314c6fecb05))
* **api:** update generated SDK content ([be2a8ad](https://github.com/scalar/galaxy-node/commit/be2a8adb9e80f636b54fb0b7a24707b5ffe8f411))
* **api:** update generated SDK content ([cf14b21](https://github.com/scalar/galaxy-node/commit/cf14b21a43e0e71a36e11a21938a1ed9c444b271))
* **api:** update generated SDK content ([7ad6604](https://github.com/scalar/galaxy-node/commit/7ad6604078371b1c414518579c1e8fefc46e5bad))
* **api:** update generated SDK content ([95c8f0f](https://github.com/scalar/galaxy-node/commit/95c8f0fe9e4de02cf525ca7be657ba6f02d72b43))

## [0.4.0](https://github.com/scalar/galaxy-node/compare/v0.3.3...v0.4.0) (2026-11-25)


### ⚠ BREAKING CHANGES

* **api:** 2 breaking changes to the SDK surface.
    - Response of `planets.list` changed from `paginated_resource` to an unnamed `application/json` body.
    - Removed schema `paginated_resource`.
* **api:** 5 breaking changes to the SDK surface.
    - Removed operation `planets.listAllData` (`GET /planets`).
    - Removed operation `planets.delteImage` (`POST /planets/{planetId}/image`).
    - Removed schema `ListAllDataResponseHeaders`.
    - Removed schema `DelteImageResponseHeaders`.
    - Removed schema `DelteImageStatus400ResponseHeaders`.

### Features

* **api:** remove operation planets.listAllData (+9 more changes) ([6407dc3](https://github.com/scalar/galaxy-node/commit/6407dc3776bf269dad847d04cccefa121afab39e))
* **api:** update response of planets.list (+2 more changes) ([88cc12d](https://github.com/scalar/galaxy-node/commit/88cc12d6e4a8d215dfd807a1a64185ce27656c3b))


### Chores

* **api:** regenerate SDK ([33e3ab2](https://github.com/scalar/galaxy-node/commit/33e3ab254e29b67840ab662fde876e709f948ff7))
* **api:** regenerate SDK ([94032a3](https://github.com/scalar/galaxy-node/commit/94032a3637fd064986f23b2ff11d12a8b230e279))
* **api:** regenerate SDK ([5e6a4d1](https://github.com/scalar/galaxy-node/commit/5e6a4d1489bc3b1263fab700c90615c450b8f8b9))

## [0.3.3](https://github.com/scalar/galaxy-node/compare/v0.3.2...v0.3.3) (2026-10-07)


### Chores

* **api:** regenerate SDK ([246e56b](https://github.com/scalar/galaxy-node/commit/246e56b91dcd34b5a823817de9c24ba140996431))
* **api:** regenerate SDK ([0fbedef](https://github.com/scalar/galaxy-node/commit/0fbedefbd566f34ec42acf62d5b564017bef7c04))
* **api:** update generated SDK content ([25e1b91](https://github.com/scalar/galaxy-node/commit/25e1b91dd668612c9123dc10a88fcb9f97472a7f))

## [0.3.2](https://github.com/scalar/galaxy-node/compare/v0.3.1...v0.3.2) (2026-09-15)


### ⚠ BREAKING CHANGES

* **api:** 3 breaking changes to the SDK surface.
    - Property `planet.habitabilityIndex` type changed from `number<float>` to `number<float>`.
    - Property `planet.physicalProperties` type changed from `object` to `object`.
    - Property `planet.atmosphere` type changed from `Array<object>` to `Array<object>`.

### Features

* **api:** update property planet.habitabilityIndex (+3 more changes) ([8d0ff7e](https://github.com/scalar/galaxy-node/commit/8d0ff7e2aa84607726ac72c6e05e27419a47ce09))


### Chores

* **api:** regenerate SDK ([d50b8ba](https://github.com/scalar/galaxy-node/commit/d50b8ba84a657eee4bd3b5c7fe70850ddd9af2f0))
* **api:** regenerate SDK ([bd18a0c](https://github.com/scalar/galaxy-node/commit/bd18a0c1eb75a759ada7bbab974213e6f72ef31b))
* **api:** update generated SDK content ([9d6483a](https://github.com/scalar/galaxy-node/commit/9d6483a04e40d1c4bccf8ef8265b3b58adf41dd1))
* release 0.3.2 ([8a2c784](https://github.com/scalar/galaxy-node/commit/8a2c78415c023eb0b8730eebc5809fcac9016def))
* release 0.3.2 ([93b41c4](https://github.com/scalar/galaxy-node/commit/93b41c48a9779d32d249322604bfa6a99d37c2b0))

## [0.3.1](https://github.com/scalar/galaxy-node/compare/v0.3.0...v0.3.1) (2026-08-28)


### Chores

* **api:** update generated SDK content ([5af8282](https://github.com/scalar/galaxy-node/commit/5af8282e55b971313b4a3688b66ec3ec499c0659))

## [0.3.0](https://github.com/scalar/galaxy-node/compare/v0.2.2...v0.3.0) (2026-08-28)


### ⚠ BREAKING CHANGES

* **api:** Removed environment `responds_with_your_request_data`.
* **api:** 3 breaking changes to the SDK surface.
    - Removed operation `planets.uploadImage` (`POST /planets/{planetId}/image`).
    - Removed schema `UploadImageResponseHeaders`.
    - Removed schema `UploadImageStatus400ResponseHeaders`.

### Features

* **api:** remove operation planets.uploadImage (+6 more changes) ([ecceda0](https://github.com/scalar/galaxy-node/commit/ecceda0f90fbcb7ae6326853f987a1587f9c2519))
* **api:** update SDK surface (2 changes) ([cf5bbda](https://github.com/scalar/galaxy-node/commit/cf5bbdabb2ed1743e82e76bb21245754bb16bfe2))

## [0.2.2](https://github.com/scalar/galaxy-node/compare/v0.2.1...v0.2.2) (2026-08-20)


### Chores

* **api:** regenerate SDK ([488a4b6](https://github.com/scalar/galaxy-node/commit/488a4b622a02c1dc1536aae4c5cb0660c794ee38))
* **api:** regenerate SDK ([c12ca4d](https://github.com/scalar/galaxy-node/commit/c12ca4da7664da500e997e5b93e01dca90ee09f6))
* **api:** regenerate SDK ([37e09c8](https://github.com/scalar/galaxy-node/commit/37e09c8bae0ab5f8b76a24790b341fa7f6289291))
* **api:** update generated SDK content ([1176697](https://github.com/scalar/galaxy-node/commit/117669772cb9fb98061ec628b5e057c04f620d5e))

## [0.2.1](https://github.com/scalar/galaxy-node/compare/v0.2.0...v0.2.1) (2026-08-07)


### Chores

* **api:** regenerate SDK ([b315220](https://github.com/scalar/galaxy-node/commit/b315220deae5b9640af843cff489b54f157695ad))
* **api:** regenerate SDK ([0709333](https://github.com/scalar/galaxy-node/commit/070933362597ed8696ac11aa9f683f5641e50ff0))

## [0.2.0](https://github.com/scalar/galaxy-node/compare/v0.1.0...v0.2.0) (2026-08-04)


### Features

* **api:** initial SDK generation ([6ccf0f2](https://github.com/scalar/galaxy-node/commit/6ccf0f2c34f44197aaf231aeee01dcd552f7a225))


### Chores

* **api:** update generated SDK content ([f47e9c9](https://github.com/scalar/galaxy-node/commit/f47e9c95de56c418406af93eedcbba289a216d2c))
