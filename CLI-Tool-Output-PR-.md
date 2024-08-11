# Benchmarking data
You can setup the benchmarking environment by following [this](https://github.com/kubearmor/KubeArmor/wiki/Kubearmor-Performance-Benchmarking-Guide) guide.
### Config 
- Node: 3 e2-custom-2-4096 (2vCPU. 4GB RAM), 1 e2-standard-4  = 4 Node Cluster
- Platform - GKE
- Workload -> [Microservices-Demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- Tool -> Locust Loadgenerator (request at front-end service)

## Report for WithoutKubeArmor - 

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | REDIS | SHIPPING | FRONTEND | AD | CART | LOAD | PAYMENT | PRODUCT | CHECKOUT | CURRENCY | EMAIL | RECOMMENDATION |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=0, Memory=0 |CPU=0, Memory=0 | 64.46067 | 0 |CPU=13.447264, Memory=7.1640625 |CPU=16.229355, Memory=31.484375 |CPU=384.47565, Memory=226.2461 |CPU=32.29988, Memory=186.63281 |CPU=133.32751, Memory=162.94922 |CPU=88.105156, Memory=127.94141 |CPU=7.0976915, Memory=70.17969 |CPU=149.06406, Memory=49.80078 |CPU=18.404984, Memory=35.714844 |CPU=195.52707, Memory=164.23828 |CPU=6.1308575, Memory=164.03906 |CPU=118.88012, Memory=240.88281 | |

## Report for WithKubeArmorVisibility - none

Users | KUBEARMOR-RELAY | KUBEARMOR | Throughput (req/s) | Percentage Drop | FRONTEND | CHECKOUT | LOAD | PRODUCT | PAYMENT | RECOMMENDATION | REDIS | SHIPPING | AD | CART | CURRENCY | EMAIL |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=79.65395, Memory=29.160156 |CPU=132.20384, Memory=966.45703 | 63.050667 | 2.187386 |CPU=390.04166, Memory=228.67969 |CPU=20.460863, Memory=42.25 |CPU=88.77888, Memory=129.19922 |CPU=151.38818, Memory=54.878906 |CPU=6.2752357, Memory=76.43359 |CPU=118.5206, Memory=242.85938 |CPU=13.716371, Memory=7.1835938 |CPU=16.33723, Memory=34.492188 |CPU=33.745003, Memory=188.86719 |CPU=116.60599, Memory=171.3711 |CPU=194.76445, Memory=167.54688 |CPU=6.4462824, Memory=163.67578 | |

## Report for WithKubeArmorVisibility - process

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | FRONTEND | CART | CHECKOUT | EMAIL | LOAD | PAYMENT | PRODUCT | RECOMMENDATION | AD | CURRENCY | REDIS | SHIPPING |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=116.512344, Memory=953.46094 |CPU=64.57246, Memory=29.050781 | 63.98 | 0.7456809 |CPU=390.00787, Memory=230.05078 |CPU=121.670944, Memory=171.4414 |CPU=19.549881, Memory=41.882812 |CPU=6.476731, Memory=161.42188 |CPU=86.184, Memory=133.34375 |CPU=6.1629596, Memory=81.54297 |CPU=149.55075, Memory=56.242188 |CPU=121.93485, Memory=240.14453 |CPU=31.31873, Memory=189.92969 |CPU=195.14584, Memory=167.95312 |CPU=14.060624, Memory=7.1523438 |CPU=16.786617, Memory=35.558594 | |

## Report for WithKubeArmorVisibility - process &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | PRODUCT | RECOMMENDATION | FRONTEND | AD | CHECKOUT | CURRENCY | EMAIL | LOAD | REDIS | SHIPPING | CART | PAYMENT |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=131.75452, Memory=954.0742 |CPU=63.592743, Memory=26.320312 | 64.09 | 0.5750392 |CPU=150.45651, Memory=58.359375 |CPU=118.10719, Memory=240.23438 |CPU=398.21942, Memory=230.07031 |CPU=32.430866, Memory=190.92188 |CPU=19.079123, Memory=42.402344 |CPU=187.13211, Memory=171.58984 |CPU=6.514278, Memory=161.48828 |CPU=89.27808, Memory=131.45703 |CPU=14.251124, Memory=7.1523438 |CPU=16.762218, Memory=36.097656 |CPU=120.22285, Memory=177.41797 |CPU=6.171861, Memory=80.859375 | |

## Report for WithKubeArmorVisibility - process &amp; network

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | CART | EMAIL | PAYMENT | SHIPPING | FRONTEND | AD | CHECKOUT | CURRENCY | LOAD | PRODUCT | RECOMMENDATION | REDIS |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=127.27171, Memory=954.3281 |CPU=79.80778, Memory=27.308594 | 64.33 | 0.20271064 |CPU=113.856255, Memory=174.47266 |CPU=6.3659062, Memory=158.30469 |CPU=5.8860307, Memory=81.296875 |CPU=16.50937, Memory=35.445312 |CPU=388.09546, Memory=228.79297 |CPU=32.201733, Memory=190.73828 |CPU=17.771158, Memory=41.296875 |CPU=184.0696, Memory=173.44531 |CPU=89.55798, Memory=131.5 |CPU=147.43336, Memory=58.875 |CPU=120.55824, Memory=238.01562 |CPU=14.244375, Memory=7.375 | |

## Report for WithKubeArmorVisibility - process, network &amp; file

Users | KUBEARMOR-RELAY | KUBEARMOR | Throughput (req/s) | Percentage Drop | CART | CHECKOUT | CURRENCY | LOAD | PAYMENT | PRODUCT | FRONTEND | AD | EMAIL | RECOMMENDATION | REDIS | SHIPPING |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=80.09752, Memory=24.691406 |CPU=138.4848, Memory=950.8164 | 63.79933 | 1.0259571 |CPU=124.5576, Memory=176.15625 |CPU=17.557701, Memory=43.890625 |CPU=191.45871, Memory=177.9375 |CPU=88.57528, Memory=133.4375 |CPU=5.739736, Memory=82.38281 |CPU=145.1658, Memory=60.1875 |CPU=384.07962, Memory=231.02734 |CPU=29.684502, Memory=191.28906 |CPU=6.25318, Memory=158.54688 |CPU=114.784096, Memory=238.53125 |CPU=13.484169, Memory=7.375 |CPU=15.480526, Memory=34.816406 | |

## Report for WithKubeArmorPolicy - process

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | RECOMMENDATION | REDIS | AD | CART | CHECKOUT | LOAD | PAYMENT | PRODUCT | SHIPPING | FRONTEND | CURRENCY | EMAIL |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=115.246956, Memory=976.6367 |CPU=65.94746, Memory=27.457031 | 64.448 | 0.019659158 |CPU=120.62455, Memory=238.51172 |CPU=14.282634, Memory=7.3632812 |CPU=31.468182, Memory=191.26953 |CPU=133.99692, Memory=178.54297 |CPU=19.39399, Memory=42.25 |CPU=89.86713, Memory=134.28516 |CPU=5.9563303, Memory=84.80469 |CPU=148.6618, Memory=61.19922 |CPU=16.729414, Memory=37.9375 |CPU=388.40247, Memory=234.09375 |CPU=188.28613, Memory=181.14062 |CPU=6.3647003, Memory=157.64844 | |

## Report for WithKubeArmorPolicy - process &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | PAYMENT | PRODUCT | REDIS | AD | CHECKOUT | LOAD | EMAIL | RECOMMENDATION | SHIPPING | FRONTEND | CART | CURRENCY |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=114.47169, Memory=977.98047 |CPU=65.280106, Memory=27.6875 | 64.64933 | -0.29267406 |CPU=5.8283668, Memory=86.88281 |CPU=149.2534, Memory=62.152344 |CPU=14.338355, Memory=7.3710938 |CPU=30.581348, Memory=191.64062 |CPU=18.78568, Memory=43.132812 |CPU=88.28948, Memory=134.3789 |CPU=6.451763, Memory=157.85938 |CPU=118.80681, Memory=238.46875 |CPU=16.997917, Memory=39.128906 |CPU=383.16028, Memory=235.42578 |CPU=123.160576, Memory=179.83984 |CPU=191.28966, Memory=185.42578 | |

## Report for WithKubeArmorPolicy - process, file and network

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | AD | CHECKOUT | EMAIL | LOAD | PAYMENT | PRODUCT | REDIS | SHIPPING | FRONTEND | CART | CURRENCY | RECOMMENDATION |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=114.58716, Memory=979.53516 |CPU=67.490685, Memory=26.523438 | 63.745335 | 1.1097245 |CPU=31.127378, Memory=192.19922 |CPU=18.628717, Memory=45.48828 |CPU=6.326373, Memory=157.89062 |CPU=85.321465, Memory=133.27344 |CPU=5.8095584, Memory=91.578125 |CPU=147.2505, Memory=62.179688 |CPU=14.466819, Memory=7.3671875 |CPU=16.076647, Memory=40.70703 |CPU=389.58148, Memory=235.82422 |CPU=133.51042, Memory=184.80078 |CPU=186.71564, Memory=187.46484 |CPU=121.22375, Memory=238.61328 | |
