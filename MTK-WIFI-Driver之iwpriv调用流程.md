MTK平台wifi驱动位置：\connectivity\wlan\core\gen2\
1、当我们使用iwpriv三方工具来操作wifi的tx功率时，有2个接口可以使用
   第一个是：iwpriv wlan0 driver "xxxxxx"
   另外一个是：iwprov wlan0 set_txpower 0 0 0 1 
   我们的wifi模块是MT6625L，目前还不支持第一种方式，因此我们主要介绍第2种方式的调用流程

2、在 gl_wext.c 文件里面
/* NOTE: name in iwpriv_args only have 16 bytes */
static const struct iw_priv_args rIwPrivTable[] = { // 我们的是这个
	{IOCTL_SET_INT, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, 0, ""},
	{IOCTL_GET_INT, 0, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, ""},
	{IOCTL_SET_INT, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 3, 0, ""},
	{IOCTL_GET_INT, 0, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 3, ""},
	{IOCTL_SET_INT, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, 0, ""},

	{IOCTL_GET_INT, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, ""},
	{IOCTL_GET_INT, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, ""},

	{IOCTL_SET_INTS, IW_PRIV_TYPE_INT | 4, 0, ""}, // 注意这个 会被iwpriv wlan0 set_txpower 0 0 0 1调用
	{IOCTL_GET_INT, 0, IW_PRIV_TYPE_INT | 50, ""},
	{IOCTL_GET_INT, 0, IW_PRIV_TYPE_CHAR | 16, ""},

	{IOCTL_SET_STRING, IW_PRIV_TYPE_CHAR | 512, 0, ""},

	{IOCTL_GET_STRING, IW_PRIV_TYPE_CHAR | 128, IW_PRIV_TYPE_CHAR | 512, ""},

	/* added for set_oid and get_oid */
	{IOCTL_SET_STRUCT, 256, 0, ""},
	{IOCTL_GET_STRUCT, 0, 256, ""},

	{IOCTL_GET_DRIVER, IW_PRIV_TYPE_CHAR | 2000, IW_PRIV_TYPE_CHAR |
		2000, "driver"},

	/* sub-ioctl definitions */
#if 0
	{PRIV_CMD_REG_DOMAIN, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, 0, "set_reg_domain"},
	{PRIV_CMD_REG_DOMAIN, 0, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, "get_reg_domain"},
#endif

#if CFG_TCP_IP_CHKSUM_OFFLOAD
	{PRIV_CMD_CSUM_OFFLOAD, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, 0, "set_tcp_csum"},
#endif /* CFG_TCP_IP_CHKSUM_OFFLOAD */

	{PRIV_CMD_POWER_MODE, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, 0, "set_power_mode"},
	{PRIV_CMD_POWER_MODE, 0, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, "get_power_mode"},

	{PRIV_CMD_WMM_PS, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 3, 0, "set_wmm_ps"},

	{PRIV_CMD_TEST_MODE, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, 0, "set_test_mode"},
	{PRIV_CMD_TEST_CMD, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, 0, "set_test_cmd"},
	{PRIV_CMD_TEST_CMD, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1,
	 "get_test_result"},
#if CFG_SUPPORT_PRIV_MCR_RW
	{PRIV_CMD_ACCESS_MCR, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, 0, "set_mcr"},
	{PRIV_CMD_ACCESS_MCR, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1,
	 "get_mcr"},
#endif
	{PRIV_CMD_SW_CTRL, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, 0, "set_sw_ctrl"},
	{PRIV_CMD_SW_CTRL, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1,
	 "get_sw_ctrl"},

#if CFG_SUPPORT_BCM && CFG_SUPPORT_BCM_BWCS
	{PRIV_CUSTOM_BWCS_CMD, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, 0, "set_bwcs"},
	/* GET STRUCT sub-ioctls commands */
	{PRIV_CUSTOM_BWCS_CMD, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1,
	 "get_bwcs"},
#endif

	/* SET STRUCT sub-ioctls commands */
	{PRIV_CMD_OID, 256, 0, "set_oid"},
	/* GET STRUCT sub-ioctls commands */
	{PRIV_CMD_OID, 0, 256, "get_oid"},

	{PRIV_CMD_BAND_CONFIG, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, 0, "set_band"},
	{PRIV_CMD_BAND_CONFIG, 0, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1, "get_band"},

	{PRIV_CMD_SET_TX_POWER, IW_PRIV_TYPE_INT | 4, 0, "set_txpower"}, // 设置tx power: ioctl编号25 类型是int
	{PRIV_CMD_GET_CH_LIST, 0, IW_PRIV_TYPE_INT | 50, "get_ch_list"},
	{PRIV_CMD_DUMP_MEM, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 1,
	 "get_mem"},

#if CFG_ENABLE_WIFI_DIRECT
	{PRIV_CMD_P2P_MODE, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, 0, "set_p2p_mode"},
#endif
	{PRIV_CMD_GET_BUILD_DATE_CODE, 0, IW_PRIV_TYPE_CHAR | 16, "get_date_code"},
	{PRIV_CMD_GET_DEBUG_CODE, 0, IW_PRIV_TYPE_CHAR | 16, "get_dbg_code"},
	/* handle any command with many input parameters */
	{PRIV_CMD_OTHER, IW_PRIV_TYPE_CHAR | 512, 0, "set_str_cmd"},

	{PRIV_CMD_DUMP_DRIVER, IW_PRIV_TYPE_CHAR | 128, IW_PRIV_TYPE_CHAR | 512, "dump_driver"},

	{PRIV_CMD_WFD_DEBUG_CODE, IW_PRIV_TYPE_INT | IW_PRIV_SIZE_FIXED | 2, 0, "set_wfd_dbg_code"},
};

static const iw_handler rIwPrivHandler[] = {
	[IOCTL_SET_INT - SIOCIWFIRSTPRIV] = priv_set_int,
	[IOCTL_GET_INT - SIOCIWFIRSTPRIV] = priv_get_int,
	[IOCTL_SET_ADDRESS - SIOCIWFIRSTPRIV] = NULL,
	[IOCTL_GET_ADDRESS - SIOCIWFIRSTPRIV] = NULL,
	[IOCTL_SET_STR - SIOCIWFIRSTPRIV] = NULL,
	[IOCTL_GET_STR - SIOCIWFIRSTPRIV] = NULL,
	[IOCTL_SET_KEY - SIOCIWFIRSTPRIV] = NULL,
	[IOCTL_GET_KEY - SIOCIWFIRSTPRIV] = NULL,
	[IOCTL_SET_STRUCT - SIOCIWFIRSTPRIV] = priv_set_struct,
	[IOCTL_GET_STRUCT - SIOCIWFIRSTPRIV] = priv_get_struct,
	[IOCTL_SET_STRUCT_FOR_EM - SIOCIWFIRSTPRIV] = priv_set_struct,
	[IOCTL_SET_INTS - SIOCIWFIRSTPRIV] = priv_set_ints, // 执行 iwpriv wlan0 set_txpower 0 0 0 1时实际会调用到这个函数
	[IOCTL_GET_INTS - SIOCIWFIRSTPRIV] = priv_get_ints,
	[IOCTL_SET_STRING - SIOCIWFIRSTPRIV] = priv_set_string,
	[IOCTL_GET_STRING - SIOCIWFIRSTPRIV] = priv_get_string,
	[IOCTL_GET_DRIVER - SIOCIWFIRSTPRIV] = priv_set_driver,
};
   当我们执行 iwpriv wlan0 set_txpower 0 0 0 1 时，实际会调用到 priv_set_ints 这个函数
   
3、继续看下 priv_set_ints 这个函数，在 gl_wext_priv.c 文件中
int
priv_set_ints(IN struct net_device *prNetDev,
	      IN struct iw_request_info *prIwReqInfo, IN union iwreq_data *prIwReqData, IN char *pcExtra) // set_txpower调用
{
	return compat_priv(prNetDev, prIwReqInfo, prIwReqData, pcExtra, _priv_set_ints); // 注意里面的参数 _priv_set_ints
}
   需要注意上面的2点，一个是参数 _priv_set_ints 另外一个是 compat_priv 函数本身

4、对于 _priv_set_ints 这个参数
/*----------------------------------------------------------------------------*/
/*!
* \brief Private ioctl set int array handler.
*
* \param[in] prNetDev Net device requested.
* \param[in] prIwReqInfo Pointer to iwreq structure.
* \param[in] prIwReqData The ioctl data structure, use the field of sub-command.
* \param[in] pcExtra The buffer with input value
*
* \retval 0 For success.
* \retval -EOPNOTSUPP If cmd is not supported.
* \retval -EINVAL If a value is out of range.
*
*/
/*----------------------------------------------------------------------------*/
static int
_priv_set_ints(IN struct net_device *prNetDev,
	      IN struct iw_request_info *prIwReqInfo, IN union iwreq_data *prIwReqData, IN char *pcExtra)
{
	UINT_32 u4SubCmd, u4BufLen, u4CmdLen;
	P_GLUE_INFO_T prGlueInfo;
	int status = 0;
	WLAN_STATUS rStatus = WLAN_STATUS_SUCCESS;
	P_SET_TXPWR_CTRL_T prTxpwr;

	ASSERT(prNetDev);
	ASSERT(prIwReqInfo);
	ASSERT(prIwReqData);
	ASSERT(pcExtra);

	if (GLUE_CHK_PR3(prNetDev, prIwReqData, pcExtra) == FALSE)
		return -EINVAL;
	prGlueInfo = *((P_GLUE_INFO_T *) netdev_priv(prNetDev));

	u4SubCmd = (UINT_32) prIwReqData->data.flags; // 获取cmd
	u4CmdLen = (UINT_32) prIwReqData->data.length; // 获取长度

	switch (u4SubCmd) { // cmd
	case PRIV_CMD_SET_TX_POWER: // 设置私有的tx power
	{
		UINT_16 i, j;
		INT_32  setting[4] = {0}; // 设置参数

		if (u4CmdLen > 4)
			return -EINVAL;
		if (copy_from_user(setting, prIwReqData->data.pointer, u4CmdLen))
			return -EFAULT;
#if !(CFG_SUPPORT_TX_POWER_BACK_OFF) // 支持关闭发送电源  我们有定义  因此这个不成立
		prTxpwr = &prGlueInfo->rTxPwr;
		if (setting[0] == 0 && prIwReqData->data.length == 4 /* argc num */) {
			/* 0 (All networks), 1 (legacy STA), 2 (Hotspot AP), 3 (P2P), 4 (BT over Wi-Fi) */
			if (setting[1] == 1 || setting[1] == 0) {
				if (setting[2] == 0 || setting[2] == 1)
					prTxpwr->c2GLegacyStaPwrOffset = setting[3];
				if (setting[2] == 0 || setting[2] == 2)
					prTxpwr->c5GLegacyStaPwrOffset = setting[3];
			}
			if (setting[1] == 2 || setting[1] == 0) {
				if (setting[2] == 0 || setting[2] == 1)
					prTxpwr->c2GHotspotPwrOffset = setting[3];
				if (setting[2] == 0 || setting[2] == 2)
					prTxpwr->c5GHotspotPwrOffset = setting[3];
			}
			if (setting[1] == 3 || setting[1] == 0) {
				if (setting[2] == 0 || setting[2] == 1)
					prTxpwr->c2GP2pPwrOffset = setting[3];
				if (setting[2] == 0 || setting[2] == 2)
					prTxpwr->c5GP2pPwrOffset = setting[3];
			}
			if (setting[1] == 4 || setting[1] == 0) {
				if (setting[2] == 0 || setting[2] == 1)
					prTxpwr->c2GBowPwrOffset = setting[3];
				if (setting[2] == 0 || setting[2] == 2)
					prTxpwr->c5GBowPwrOffset = setting[3];
			}
		} else if (setting[0] == 1 && prIwReqData->data.length == 2) {
			prTxpwr->ucConcurrencePolicy = setting[1];
		} else if (setting[0] == 2 && prIwReqData->data.length == 3) {
			if (setting[1] == 0) {
				for (i = 0; i < 14; i++)
					prTxpwr->acTxPwrLimit2G[i] = setting[2];
			} else if (setting[1] <= 14)
				prTxpwr->acTxPwrLimit2G[setting[1] - 1] = setting[2];
		} else if (setting[0] == 3 && prIwReqData->data.length == 3) {
			if (setting[1] == 0) {
				for (i = 0; i < 4; i++)
					prTxpwr->acTxPwrLimit5G[i] = setting[2];
			} else if (setting[1] <= 4)
				prTxpwr->acTxPwrLimit5G[setting[1] - 1] = setting[2];
		} else if (setting[0] == 4 && prIwReqData->data.length == 2) {
			if (setting[1] == 0)
				wlanDefTxPowerCfg(prGlueInfo->prAdapter);
			rStatus = kalIoctl(prGlueInfo,
					   wlanoidSetTxPower,
					   prTxpwr,
					   sizeof(SET_TXPWR_CTRL_T), TRUE, FALSE, FALSE, FALSE, &u4BufLen);
		} else
			return -EFAULT;
#else

#if 0
		DBGLOG(REQ, INFO, "Tx power num = %d\n", prIwReqData->data.length); // tx power number

		DBGLOG(REQ, INFO, "Tx power setting = %d %d %d %d\n",
			setting[0], setting[1], setting[2], setting[3]); // tx power setting
#endif
		prTxpwr = &prGlueInfo->rTxPwr;
		if (setting[0] == 0 && prIwReqData->data.length == 4 /* argc num */) {
			/* 0 (All networks), 1 (legacy STA), 2 (Hotspot AP), 3 (P2P), 4 (BT over Wi-Fi) */
			if (setting[1] == 1 || setting[1] == 0) {
				if (setting[2] == 0 || setting[2] == 1)
					prTxpwr->c2GLegacyStaPwrOffset = setting[3];
				if (setting[2] == 0 || setting[2] == 2)
					prTxpwr->c5GLegacyStaPwrOffset = setting[3];
			}
			if (setting[1] == 2 || setting[1] == 0) {
				if (setting[2] == 0 || setting[2] == 1)
					prTxpwr->c2GHotspotPwrOffset = setting[3];
				if (setting[2] == 0 || setting[2] == 2)
					prTxpwr->c5GHotspotPwrOffset = setting[3];
			}
			if (setting[1] == 3 || setting[1] == 0) {
				if (setting[2] == 0 || setting[2] == 1)
					prTxpwr->c2GP2pPwrOffset = setting[3];
				if (setting[2] == 0 || setting[2] == 2)
					prTxpwr->c5GP2pPwrOffset = setting[3];
			}
			if (setting[1] == 4 || setting[1] == 0) {
				if (setting[2] == 0 || setting[2] == 1)
					prTxpwr->c2GBowPwrOffset = setting[3];
				if (setting[2] == 0 || setting[2] == 2)
					prTxpwr->c5GBowPwrOffset = setting[3];
			}
		} else if (setting[0] == 1 && prIwReqData->data.length == 2) {
			prTxpwr->ucConcurrencePolicy = setting[1];
		} else if (setting[0] == 2 && prIwReqData->data.length == 3) {
			if (setting[1] == 0) {
				for (i = 0; i < 14; i++)
					prTxpwr->acTxPwrLimit2G[i] = setting[2];
			} else if (setting[1] <= 14)
				prTxpwr->acTxPwrLimit2G[setting[1] - 1] = setting[2];
		} else if (setting[0] == 3 && prIwReqData->data.length == 3) {
			if (setting[1] == 0) {
				for (i = 0; i < 4; i++)
					prTxpwr->acTxPwrLimit5G[i] = setting[2];
			} else if (setting[1] <= 4)
				prTxpwr->acTxPwrLimit5G[setting[1] - 1] = setting[2];
		} else if (setting[0] == 4 && prIwReqData->data.length == 2) {
			if (setting[1] == 0)
				wlanDefTxPowerCfg(prGlueInfo->prAdapter);
			rStatus = kalIoctl(prGlueInfo,
				wlanoidSetTxPower,
				prTxpwr,
				sizeof(SET_TXPWR_CTRL_T), TRUE, FALSE, FALSE, FALSE, &u4BufLen);
		} else if (setting[0] == 5 && prIwReqData->data.length == 4) {
			UINT_8 ch = setting[1];
			UINT_8 modulation = setting[2];
			INT_8 offset = setting[3];
			P_MITIGATED_PWR_BY_CH_BY_MODE pOffsetEntry;

			j = 0;
			do {
				pOffsetEntry = &(prTxpwr->arRlmMitigatedPwrByChByMode[j++]);
				if (ch == 0)
					break;

				if (ch == pOffsetEntry->channel) {
					switch (modulation) {
					case 0:
						pOffsetEntry->mitigatedCckDsss = offset;
						pOffsetEntry->mitigatedOfdm = offset;
						pOffsetEntry->mitigatedHt20 = offset;
						pOffsetEntry->mitigatedHt40 = offset;
					break;
					case 1:
						pOffsetEntry->mitigatedCckDsss = offset;
					break;
					case 2:
						pOffsetEntry->mitigatedOfdm = offset;
					break;
					case 3:
						pOffsetEntry->mitigatedHt20 = offset;
					break;
					case 4:
						pOffsetEntry->mitigatedHt40 = offset;
					break;
					default:
						return -EFAULT;
					}
				}
			} while (j < 40);
		} else
			return -EFAULT;
#endif
	}

	return status;
	default:
		break;
	}

	return status;
}

5、对于 compat_priv 本身
// 5个参数 compat_priv(prNetDev, prIwReqInfo, prIwReqData, pcExtra, _priv_set_ints);
static int compat_priv(IN struct net_device *prNetDev,
	     IN struct iw_request_info *prIwReqInfo,
	     IN union iwreq_data *prIwReqData, 
	     IN char *pcExtra,
	     int (*priv_func)(IN struct net_device *prNetDev,IN struct iw_request_info *prIwReqInfo, IN union iwreq_data *prIwReqData, IN char *pcExtra))
{
	struct iw_point *prIwp;
	int ret = 0;
#ifdef CONFIG_COMPAT // 这个我们也没有定义
	struct compat_iw_point *iwp_compat = NULL;
	struct iw_point iwp;
#endif

	if (!prIwReqData)
		return -EINVAL;

#ifdef CONFIG_COMPAT // 这个我们也没有定义
	if (prIwReqInfo->flags & IW_REQUEST_FLAG_COMPAT) {
		iwp_compat = (struct compat_iw_point *) &prIwReqData->data;
		iwp.pointer = compat_ptr(iwp_compat->pointer);
		iwp.length = iwp_compat->length;
		iwp.flags = iwp_compat->flags;
		prIwp = &iwp;
	} else
#endif
	prIwp = &prIwReqData->data;


	ret = priv_func(prNetDev, prIwReqInfo, (union iwreq_data *)prIwp, pcExtra);

#ifdef CONFIG_COMPAT // 这个我们也没有定义
	if (prIwReqInfo->flags & IW_REQUEST_FLAG_COMPAT) {
		iwp_compat->pointer = ptr_to_compat(iwp.pointer);
		iwp_compat->length = iwp.length;
		iwp_compat->flags = iwp.flags;
	}
#endif
	return ret;
}
    
