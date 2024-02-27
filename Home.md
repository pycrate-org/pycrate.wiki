Welcome to the pycrate wiki!

Have a look at the following topics:
- how to use [pycrate core objects](./Using-pycrate-core-objects)
- how to [parse media files](./Parsing-media-files)
- how to [compile ASN.1 specifications](./Compiling-asn1-specifications)
- how to use the [pycrate ASN.1 runtime](./Using-the-pycrate-asn1-runtime)
- how to [translate and use CSN.1 definitions](./Using-the-pycrate-csn1-translator-and-runtime)
- how to encode and decode [mobile NAS messages](./Mobile-nas-messages)
- how to encode and decode [GTP-C](./Working-with-GTPC) signalling
- how to run the [pycrate mobile core network simulator](./Mobile-core-network-simulator)

Some external resources related to pycrate can be found online too:
- a short presentation of the project during the [SSTIC 2018 conference](https://www.sstic.org/2018/presentation/pycrate/) (in french)
- a presentation of the library by Vadim Yanitskiy during the [osmodevcall on the 2021/05/28](https://people.osmocom.org/tnt/osmodevcall/osmodevcall-20210528-fixeria-pycrate_vp9.webm)
- a description by P1 Security of the [quirks related to the TCAP-MAP protocol](https://www.p1sec.com/blog/working-with-tcap-map-the-efficient-way-with-pycrate), and how pycrate can handle it;
   unfortunately, the blog post layout seems broken
- two extremely detailed reports in which the Taszk team explains how to use pycrate's CSN.1 runtime to trigger buggy CSN.1 implementations in [Huawei Kirin](https://i.blackhat.com/USA21/Wednesday-Handouts/US-21-Komaromy-How-To-Tame-Your-Unicorn-wp.pdf) baseband 
   in 2021 and [Mediatek Helio](https://labs.taszk.io/articles/post/mtk_baseband_csn1_exploitation/) baseband in 2022
- a project from Fabricio Ferraz on [emulating an eNB toward a 4G core network](https://fabricioapps.blogspot.com/2020/07/mme-part-i-enb-emulator.html), relying on pycrate for handling the S1AP protocol
- a project from P1 Security, [QCSuper](https://github.com/P1sec/QCSuper), for dumping logs out of Qualcomm baseband and where pycrate is used to decode reassembled 3G SIBs
- a project to run an [OMA SUPL server](https://github.com/qypluobo/supl-server)
- the [Mobile Sentinel](https://github.com/RUB-SysSec/mobile_sentinel) project from RUB to analyze over-the-air signalling within Qualcomm-based handsets
- a [fork of the 4G UE](https://gitea.osmocom.org/fixeria/srsRAN) implementation from the srsRAN project to support the external NAS stack, implemented by Vadim Yanitskiy
