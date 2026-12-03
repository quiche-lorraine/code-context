# Changelog

## [1.3.0](https://github.com/quiche-lorraine/code-context/compare/quiche-lorraine/code-context-v1.2.0...quiche-lorraine/code-context-v1.3.0) (2026-12-03)


### Features

* add MCP server, cross-reference graph, incremental cache, and 5 analysis improvements ([26c58ed](https://github.com/quiche-lorraine/code-context/commit/26c58ed5f485cd0419aeb5516356ac10ecc8a8b3))
* compatibilité Symfony 6.4 LTS ([5c67635](https://github.com/quiche-lorraine/code-context/commit/5c676358163e898b7a5c6e73593b699013a32826))
* compatibilité Symfony 6.4 LTS ([35a84bf](https://github.com/quiche-lorraine/code-context/commit/35a84bf57573d2b9abe6c856fdc2a28c90788be2))
* Flex recipe + fix entities/commands/services markdown generators ([b486bb6](https://github.com/quiche-lorraine/code-context/commit/b486bb66981576a1174a351a319bbffabc2906d3))
* Flex recipe + fix entities/commands/services MD generators ([b23ab1d](https://github.com/quiche-lorraine/code-context/commit/b23ab1d4e13acf236586e59dbddc2473f0ff9177))
* MCP server, cross-reference graph, incremental cache + 5 améliorations ([4741724](https://github.com/quiche-lorraine/code-context/commit/47417248ec99e3f2f7574b5779f3528748fe47c1))
* **mcp:** fix stdout buffering + enrichir le serveur MCP (issue [#13](https://github.com/quiche-lorraine/code-context/issues/13)) ([4614dc2](https://github.com/quiche-lorraine/code-context/commit/4614dc28c90b3cdb231e07dd63361b29bdeeedc5))
* **mcp:** fix stdout buffering + enrichir le serveur MCP (issue [#13](https://github.com/quiche-lorraine/code-context/issues/13)) ([e721126](https://github.com/quiche-lorraine/code-context/commit/e721126e8df8eb5cefe2f72998a3f2f499342bc8))
* **mcp:** outils Symfony — voters, message handlers, event subscribers, workflows ([32e33e7](https://github.com/quiche-lorraine/code-context/commit/32e33e79176f373b567669a69b825f95d83af484))
* **mcp:** outils Symfony — voters, message handlers, event subscribers, workflows (issue [#13](https://github.com/quiche-lorraine/code-context/issues/13)) ([61aa9c8](https://github.com/quiche-lorraine/code-context/commit/61aa9c866f1e63358d9184c45cf82ca6a091f8d7))
* **mcp:** P2/P3 — search_method, get_route, pagination get_routes, désambiguïsation get_class ([2258ebf](https://github.com/quiche-lorraine/code-context/commit/2258ebf9b854a2a74ec8265924038ae4b43d07da))
* **mcp:** P2/P3 — search_method, get_route, pagination get_routes, désambiguïsation get_class (issue [#13](https://github.com/quiche-lorraine/code-context/issues/13)) ([da0d451](https://github.com/quiche-lorraine/code-context/commit/da0d451738c0a9c6d4c91a2afbaf51414501826c))
* recipe Flex multi-agents + InitCommand --agent + McpManifestMerger ([76bd66d](https://github.com/quiche-lorraine/code-context/commit/76bd66d52646a1296b0b0a7515fd9518b7a5ca34))
* recipe multi-agents + InitCommand --agent + McpManifestMerger ([65572ab](https://github.com/quiche-lorraine/code-context/commit/65572ab774ad6a931ff5768f107d01f7e881ef03))


### Bug Fixes

* **cli:** report the real package version in `code-context --version` (it always showed 0.1.0) ([fa46cf6](https://github.com/quiche-lorraine/code-context/commit/fa46cf6a7fc242a151f5342b464f3808a7c492cc))
* corriger le répertoire de sortie code-context-out → .code-context ([d438c89](https://github.com/quiche-lorraine/code-context/commit/d438c89e2d2593fce7ac1acab484da37ee77a94f))
* corriger le répertoire de sortie code-context-out → .code-context ([e26dc5f](https://github.com/quiche-lorraine/code-context/commit/e26dc5f529ca379109d3d6387ac17cd597970ac0))
* invoquer le serveur MCP via php avec output_buffering=0 et memory_limit=512M ([6fe1d85](https://github.com/quiche-lorraine/code-context/commit/6fe1d85cb6a5b2d6e1aea67c7798286d1af3f883))
* invoquer le serveur MCP via php avec output_buffering=0 et memory_limit=512M ([3c91c29](https://github.com/quiche-lorraine/code-context/commit/3c91c297f9542d1958d6695e70a5c6bfa81284a3))
* remove typed constants for PHP 8.2 compatibility ([e5467a5](https://github.com/quiche-lorraine/code-context/commit/e5467a5304444e880c735c70d1f4d5eed54345f7))
* remove typed constants for PHP 8.2 compatibility ([7196caf](https://github.com/quiche-lorraine/code-context/commit/7196caf5f5d89aba6c51efe3a82d49f98b18dd38))
* remplacer addCommand() par add() dans Application ([c7cd7ef](https://github.com/quiche-lorraine/code-context/commit/c7cd7efbacb216360a5c0e2990eae596b51f614f))
* remplacer addCommand() par add() dans Application ([0e574ee](https://github.com/quiche-lorraine/code-context/commit/0e574ee8778bcd13ca6141e7f277971b4709f845))
* restore missing FileScanner use statement in GenerateCommand ([987a481](https://github.com/quiche-lorraine/code-context/commit/987a4815b53b1b42431bab7d19f8b9017a626c5c))
* retirer l'endpoint Flex du README (GitHub raw n'est pas une API Flex) ([23a8042](https://github.com/quiche-lorraine/code-context/commit/23a8042c577dc4c6cb9845bc30b76aca9990fc5c))
