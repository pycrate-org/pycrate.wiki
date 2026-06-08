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
- a description by P1 Security of the [quirks related to the TCAP-MAP protocol](https://web.archive.org/web/20220928185514/https://labs.p1sec.com/2019/11/12/working-with-tcap-map-the-efficient-way-with-pycrate/), and how pycrate can handle it;
   unfortunately, the original blog post had been deleted but hopefully the Internet archive has it available
- two extremely detailed reports in which the Taszk team explains how to use pycrate's CSN.1 runtime to trigger buggy CSN.1 implementations in [Huawei Kirin](https://i.blackhat.com/USA21/Wednesday-Handouts/US-21-Komaromy-How-To-Tame-Your-Unicorn-wp.pdf) baseband 
   in 2021 and [Mediatek Helio](https://labs.taszk.io/articles/post/mtk_baseband_csn1_exploitation/) baseband in 2022
- a project from Fabricio Ferraz on [emulating an eNB toward a 4G core network](https://fabricioapps.blogspot.com/2020/07/mme-part-i-enb-emulator.html), relying on pycrate for handling the S1AP protocol
- a project from P1 Security, [QCSuper](https://github.com/P1sec/QCSuper), for dumping logs out of Qualcomm baseband and where pycrate is used to decode reassembled 3G SIBs
- a project to run an [OMA SUPL server](https://github.com/qypluobo/supl-server)
- the [Mobile Sentinel](https://github.com/RUB-SysSec/mobile_sentinel) project from RUB to analyze over-the-air signalling within Qualcomm-based handsets
- a [fork of the 4G UE](https://gitea.osmocom.org/fixeria/srsRAN) implementation from the srsRAN project to support the external NAS stack, implemented by Vadim Yanitskiy
- a 5GC [LMF](https://github.com/LucaPetrucci/LMF) implemented in Python relying on Pycrate ASN.1 modules for the LPP and NRPP positioning protocols 
- an example [O-RAN xAPP](https://github.com/alexandre-huff/hw-python-xapp) developed with Python and relying on pycrate-generated modules for the ASN.1 protocols E2AP and E2SM-KPM
- a 5G Core Network [traffic generator](https://github.com/tariromukute/CoreNetworkTrafficGenerator) relying on pycrate for the NGAP and NAS protocols
- an [ASN.1 playground](https://amenitypj.in/asn1Play) focused on eSIM GSMA SGP.22 and eUICC profile packages, and relying on pycrate for the ASN.1 modules
- an example [V2X library](https://github.com/michigan-traffic-lab/pyV2XLib) in which pycrate is used to support J2735 and J3224 ASN.1 modules 
- an integration of pycrate ASN.1 module for ETSI ITS on top of custom [Scapy modules](https://github.com/Boslx/scapy-etsi-its) for C-ITS
- a tiny [ASN.1 fuzzer](https://github.com/Boslx/pycrate-asn1-fuzzer) relying on the pycrate's ASN.1 runtime
