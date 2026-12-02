## 2.4.7 (2026-12-01)

### Dependency updates

- update dependency se.bjurr.violations:violations-lib to v3.0.4 (#29) ([f02ea](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/f02eadedb472aa7) renovate[bot])  
- update dependency gradle to v9.9.3 (#28) ([70956](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/70956c3320f7d38) renovate[bot])  
- update dependency gradle to v9.9.2 (#27) ([e1f2a](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/e1f2aa54373080a) renovate[bot])  
- update dependency gradle to v9.9.1 (#26) ([ef24b](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/ef24b1e63a41ec4) renovate[bot])  
- update dependency gradle to v9.9.0 (#25) ([70cb2](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/70cb2abbc3975ed) renovate[bot])  
- update dependency se.bjurr.violations:violation-comments-to-bitbucket-server-lib to v3.2.4 (#24) ([b7064](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/b706483b95360c9) renovate[bot])  
- update plugin se.bjurr.gradle.bundle-command-shadow to v2.4.5 (#23) ([1702d](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/1702dbba203f084) renovate[bot])  
## 2.4.6 (2026-10-28)

### Dependency updates

- update dependency se.bjurr.violations:violations-lib to v3.0.3 (#22) ([b87b4](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/b87b4ae7b406761) renovate[bot])  
- update dependency gradle to v9.8.2 (#21) ([e820a](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/e820af8c683c720) renovate[bot])  
- update dependency gradle to v9.8.1 (#20) ([edcdc](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/edcdc2269210ab6) renovate[bot])  
- update dependency se.bjurr.violations:violation-comments-to-bitbucket-server-lib to v3.2.3 (#18) ([ff712](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/ff7129cf90ac5f4) renovate[bot])  
## 2.4.5 (2026-10-03)

### Bug Fixes

-  remove literal quotes from gradle.properties description ([4ee94](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/4ee94992e9e4227) Tomas Bjerre)  

### Dependency updates

- update plugin se.bjurr.gradle.bundle-command-shadow to v2.4.1 (#16) ([c41ec](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/c41ecbc7c0e0cce) renovate[bot])  
- update dependency se.bjurr.violations:violations-lib to v3.0.2 (#17) ([d5872](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/d58726d6cd3f295) renovate[bot])  
## 2.4.3 (2026-09-14)

### Bug Fixes

-  using SIGNING_PASSWORD to replace signing.password that does not work in Github actions ([4eb89](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/4eb8939a0b6b170) Tomas Bjerre)  
-  using SIGNING_PASSWORD to replace signing.password that does not work in Github actions ([4311c](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/4311c628b935203) Tomas Bjerre)  

### Other changes

**Add missing draft-release workflow so releases get drafted like sibling repos**


[ebc21](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/ebc21c28fa2df72) Tomas Bjerre *2026-09-14 20:03:04*

**Superseded by centralized publish-draft-releases.yaml in .github**


[bb12f](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/bb12f2cc5e46f85) Tomas Bjerre *2026-09-14 19:58:41*

**Auto-publish pending draft releases weekly**


[28065](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/280658d8334d0ab) Tomas Bjerre *2026-09-14 19:47:41*

**Use shared reusable release workflow**

* Replace the repo-local release.yaml body with a call to 
* tomasbjerre/.github&#x27;s gradle-npm-maven-docker-release.yaml reusable 
* workflow, so the release steps are maintained in one place. 
* Co-Authored-By: Claude Sonnet 5 &lt;noreply@anthropic.com&gt; 
* Claude-Session: https://claude.ai/code/session_017K9KgD31eJFz7wu9b2C7XE 

[b6191](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/b6191611b6a359a) Tomas Bjerre *2026-09-14 11:25:54*


## 2.4.2 (2026-09-13)

## 2.4.1 (2026-09-13)

### Bug Fixes

-  suppress false-positive PMD ImmutableField warnings on picocli options ([6584b](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/6584b67565b823d) Tomas Bjerre)  

### Other changes


## 2.3.1 (2025-10-05)

### Bug Fixes

-  docfx message_severity ([b5358](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/b5358c4880ed410) Tomas Bjerre)  

## 2.3.0 (2025-09-28)

### Features

-  PMD CPD 7 ([95085](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/950855697401df4) Tomas Bjerre)  

## Unreleased ()

### Features

-  dependencies ([cca66](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/cca665e52f0afbd) Tomas Bjerre)  
-  new build script ([29493](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/29493a7433c18be) Tomas Bjerre)  

## 2.1.1 (2024-04-02)

### Bug Fixes

-  avoid repeated message in the Coverity parser ([40afc](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/40afcf22cc7813a) Tomas Bjerre)  

## 2.1.0 (2024-03-24)

### Features

-  coverity parser ([dfa14](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/dfa148a29ea772a) Tomas Bjerre)  

## 2.0.0 (2024-01-27)

### Breaking changes

-  JsonPath 2.9.0, Gson 2.10 and Java 11 ([74d0f](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/74d0f5e7d1b87d4) Tomas Bjerre)  

## 1.41.1 (2023-09-17)

### Bug Fixes

-  allow MSBuild in Program Files (x86) and support NU1701 ([2c88d](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/2c88d2bfdbc0d54) Tomas Bjerre)  

## 1.41.0 (2023-03-26)

### Features

-  stepping violations-lib ([c9d07](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/c9d07078ce5f6a5) Tomas Bjerre)  

## 1.40.2 (2022-12-28)

### Bug Fixes

-  faulty release script... ([8108a](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/8108a43fc2aae1b) Tomas Bjerre)  

## 1.40.1 (2022-12-28)

### Bug Fixes

-  stepping dependencies ([240a5](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/240a5dc21cd8b76) Tomas Bjerre)  

## 1.40.0 (2022-09-01)

### Features

-  stepping violations-lib ([d2ce0](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/d2ce00982ae4425) Tomas Bjerre)  

## 1.39.0 (2022-03-27)

### Features

-  stepping lib versions ([e7425](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/e742585aafb2895) Tomas Bjerre)  

## 1.38.0 (2021-12-07)

### Features

-  more parsers ([645a7](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/645a71b1f4a655d) Tomas Bjerre)  
-  using npm-java-runner ([07533](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/07533cfca035404) Tomas Bjerre)  

## 1.37.0 (2021-06-16)

### Features

-  MSBuild parser ([db3b3](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/db3b356ca8f66dd) Tomas Bjerre)  

## 1.36.0 (2021-04-05)

### Other changes

**release script**


[52ebf](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/52ebf4e5de3a214) Tomas Bjerre *2021-04-05 15:50:51*


## 1.35.0 (2021-04-05)

### Other changes

**new build script**


[45f30](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/45f30ffc072cc03) Tomas Bjerre *2021-04-05 12:07:07*


## 1.34.0 (2021-04-05)

### Other changes

**new build script**


[d436b](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/d436b16b05d3523) Tomas Bjerre *2021-04-05 12:04:50*


## 1.32 (2020-12-06)

### Other changes

**Making isIgnored public jenkinsci/violation-comments-to-stash-plugin#72**


[b30f3](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/b30f3926e253ec6) Tomas Bjerre *2020-12-06 10:41:52*


## 1.31 (2020-12-06)

### Other changes

**Making isIgnored public jenkinsci/violation-comments-to-stash-plugin#72**


[4ec4a](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/4ec4adec5549b62) Tomas Bjerre *2020-12-06 10:26:00*


## 1.30 (2020-09-27)

### Other changes

**Rewriting PiTestParser parser #101**


[2b7d2](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/2b7d2ef9db922b5) Tomas Bjerre *2020-09-27 16:27:23*


## 1.29 (2020-09-27)

### Other changes

**Rewriting parsers**


[e9f0e](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/e9f0e4a673244ea) Tomas Bjerre *2020-09-27 15:47:39*


## 1.28 (2020-09-25)

### Other changes

**Supporting jest-junit**


[3465f](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/3465ff01e666ef1) Tomas Bjerre *2020-09-25 18:55:32*


## 1.27 (2020-09-23)

### Other changes

**Allow Checkstyle reports with no line**


[8cb04](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/8cb0436947300b4) Tomas Bjerre *2020-09-23 16:55:26*


## 1.23 (2020-09-14)

### Other changes

**Generic parser**


[cad83](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/cad8315bd87db22) Tomas Bjerre *2020-09-14 16:15:56*

**Travis with openjdk8**


[4781e](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/4781eb9c078e998) Tomas Bjerre *2020-09-05 07:02:12*


## 1.22 (2020-09-05)

### Other changes

**adjusting message of junit parser**


[a1547](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/a154720fa85d675) Tomas Bjerre *2020-09-05 06:39:11*


## 1.21 (2020-09-04)

### Other changes

**Support JUNI reports without message**


[cf59d](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/cf59d1736f7cdbe) Tomas Bjerre *2020-09-04 15:45:32*


## 1.20 (2020-09-01)

### Other changes

**VIOLATIONS_KEYSTORE_PATH tomasbjerre/violation-comments-to-bitbucket-server-lib#14**


[19041](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/190417259002408) Tomas Bjerre *2020-09-01 14:32:41*


## 1.19 (2020-08-29)

### Other changes

**doc**


[ba1cb](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/ba1cb441a9a9822) Tomas Bjerre *2020-08-29 14:07:34*

**update lib version**


[0c6c6](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/0c6c6155a75dd17) Anirudh Bagri *2020-08-29 13:57:34*

**add support for certifiacte authentication using latest violation lib library**


[c673d](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/c673d847ac7c216) Anirudh Bagri *2020-08-29 13:44:22*


## 1.18 (2020-07-05)

## 1.17 (2020-07-05)

## 1.16 (2020-07-04)

## 1.15 (2020-07-03)

## 1.14 (2020-07-02)

## 1.13 (2020-03-10)

### Other changes

**Removing tabs jenkinsci/violation-comments-to-stash-plugin#69**


[969f6](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/969f6b7d051498c) Tomas Bjerre *2020-03-10 15:32:51*


## 1.12 (2020-03-09)

### Other changes

**More logging jenkinsci/violation-comments-to-stash-plugin#69**


[57fbe](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/57fbefe52b40bf8) Tomas Bjerre *2020-03-09 18:08:32*


## 1.11 (2020-03-03)

### Other changes

**XUnit tomasbjerre/violations-lib#84**


[fafb0](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/fafb026775b1a11) Tomas Bjerre *2020-03-03 16:53:49*


## 1.10 (2020-02-03)

### Other changes

**CPPCheckParser with auto closed <error/> tags tomasbjerre/violations-lib#82**


[63dd9](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/63dd98c3a8fc502) Tomas Bjerre *2020-02-03 16:23:34*


## 1.9 (2020-01-03)

### Other changes

**Add support for sonar issue report formats >= v7.5 tomasbjerre/violations-lib#80**


[d1d45](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/d1d45d76d1b1731) Tomas Bjerre *2020-01-03 07:17:05*


## 1.8 (2019-12-31)

### Other changes

**doc**


[f628f](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/f628fad79aa7e8a) Tomas Bjerre *2019-12-31 06:48:03*

**Add missing argument to withArguments function**

* Fix for https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/issues/1 

[ceb66](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/ceb66b06be0ada0) Zakey Faieq *2019-12-30 21:08:33*

**doc**


[b39f0](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/b39f06d346771f8) Tomas Bjerre *2019-10-09 17:01:49*

**Create FUNDING.yml**


[568dc](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/568dc05580dafc4) Tomas Bjerre *2019-09-28 07:03:16*


## 1.7 (2019-08-03)

### Other changes

**Changing name of JSHINT parser to JSLINT**


[937ec](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/937eca592cca31b) Tomas Bjerre *2019-08-03 11:19:19*


## 1.6 (2019-06-16)

### Other changes

**commentOnlyChangedFiles**


[5a75d](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/5a75d6f8c5082bc) Tomas Bjerre *2019-06-16 17:09:54*

**changelog**


[b1d48](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/b1d48b0d8a46e2e) Tomas Bjerre *2019-06-15 19:18:13*


## 1.5 (2019-06-15)

### Other changes

**Artity 4 on -v**


[46521](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/4652113b9962bff) Tomas Bjerre *2019-06-15 19:07:20*


## 1.4 (2019-06-01)

### Other changes

**doc**


[237be](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/237be4f40c4a140) Tomas Bjerre *2019-06-01 18:52:01*


## 1.3 (2019-06-01)

### Other changes

**doc**


[0f642](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/0f6427fde1a44b1) Tomas Bjerre *2019-06-01 17:58:11*


## 1.2 (2019-06-01)

### Other changes

**doc**


[6aa34](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/6aa34bd54369ceb) Tomas Bjerre *2019-06-01 15:34:07*


## 1.0 (2019-06-01)

### Other changes

**Initial**


[4f6d8](https://github.com/tomasbjerre/violation-comments-to-bitbucket-server-command-line/commit/4f6d879cdc95f69) Tomas Bjerre *2019-06-01 15:15:06*


