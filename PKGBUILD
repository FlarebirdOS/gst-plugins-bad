pkgname=(
    gst-plugins-bad
    gst-plugins-bad-libs
)
pkgbase=gst-plugins-bad
pkgver=1.26.6
pkgrel=1
pkgdesc="Multimedia graph framework"
arch=('x86_64')
url="https://gstreamer.freedesktop.org"
license=('LGPL-2.1-or-later')
depends=(
    "gstreamer>=${pkgver}"
    'gst-plugins-base-libs'
)
makedepends=(
    'meson'
    'glib2-devel'
    'gobject-introspection'
)
source=(https://gstreamer.freedesktop.org/src/gst-plugins-bad/${pkgbase}-${pkgver}.tar.xz)
sha256sums=(b3bf4b1ad3017eac1fcf1209eae8a61208f8ef43b9b1ef99b9366acf14d74a79)

build() {
    cd ${pkgbase}-${pkgver}

    local meson_args=(
        -D package-name="GStreamer (Flarebird Linux)"
        -D package-origin="https://flarebirdos.github.io"
        -D gpl=enabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_gst-plugins-bad() {
    pkgdesc+=" - bad plugins"
    depends+=(
        "gst-plugins-bad-libs=${pkgver}"
    )

    cd ${pkgbase}-${pkgver}

    ${meson_install} ${pkgdir}

    _pick gst-plugins-bad-libs ${pkgdir}/usr/include/gstreamer-1.0/gst/audio/{audio-bad-prelude,gstnonstreamaudiodecoder,gstplanaraudioadapter}.h
    _pick gst-plugins-bad-libs ${pkgdir}/usr/include/gstreamer-1.0/gst/{analytics,basecamerabinsrc,codecparsers,cuda,insertbin,interfaces,isoff,mpegts,mse,play,player,sctp,transcoder,uridownloader,webrtc}
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/libgst{adaptivedemux,analytics,badaudio,basecamerabinsrc,codecparsers,codecs,cuda,dxva,insertbin,isoff,mpegts,mse}-1.0.so*
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/libgst{photography,play,player,sctp,transcoder,uridownloader,webrtc}-1.0.so*
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/pkgconfig/gstreamer-{analytics,bad-audio,codecparsers,cuda,insertbin,mpegts,mse,photography,play,player,sctp,transcoder,webrtc}-1.0.pc
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/girepository-1.0/{CudaGst,Gst{Analytics,BadAudio,Codecs,Cuda,Dxva,InsertBin,Mpegts,Mse,Play,Player,Transcoder,WebRTC}}-1.0.typelib

    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/pkgconfig/gstreamer-plugins-bad-1.0.pc
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaccurip.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstadpcmdec.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstadpcmenc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaiff.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstasfmux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiobuffersplit.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiofxbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiolatency.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiomixmatrix.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiovisualizers.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstautoconvert.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstbayer.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstcamerabin.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstcodecalpha.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstcodectimestamper.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstcoloreffects.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdebugutilsbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdecklink.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdvb.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdvbsubenc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdvbsuboverlay.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdvdspu.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstfaceoverlay.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstfbdevsink.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstfestival.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstfieldanalysis.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstfreeverb.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstfrei0r.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstgaudieffects.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstgdp.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstgeometrictransform.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstid3tag.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstinsertbin.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstinter.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstinterlace.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstipcpipeline.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstivfparse.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstivtc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstjp2kdecimator.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstjpegformat.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstkms.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstlegacyrawparse.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmidi.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmpegpsdemux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmpegpsmux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmpegtsdemux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmpegtsmux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmse.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmxf.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstnetsim.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstnvcodec.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstpcapparse.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstpnm.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstproxy.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstremovesilence.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrfbsrc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrist.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrtmp2.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrtpmanagerbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrtponvif.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsdpelem.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsegmentclip.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstshm.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsiren.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsmooth.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstspeed.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsubenc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstswitchbin.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgsttensordecoders.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgsttranscode.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstunixfd.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstuvcgadget.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstuvch264.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstv4l2codecs.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideofiltersbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideoframe_audiolevel.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideoparsersbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideosignal.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvmnc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgsty4mdec.so

    _pick gst-plugins-bad-libs ${pkgdir}/usr/share/gstreamer-1.0/encoding-profiles
    _pick gst-plugins-bad-libs ${pkgdir}/usr/share/gstreamer-1.0/presets/GstFreeverb.prs

    _pick gst-plugins-bad-libs ${pkgdir}/usr/share/locale/*/LC_MESSAGES/gst-plugins-bad-1.0.mo

    _pick gst-plugins-bad-libs ${pkgdir}/usr/bin/gst-transcoder-1.0
}

package_gst-plugins-bad-libs() {
    pkgdesc+=" - bad"
    depends=(
        "gst-plugins-base-libs=${pkgver}"
        "gstreamer=${pkgver}"
    )

    mv ${pkgname}/* ${pkgdir}
}
