		using System;
		using System.Configuration;
		using System.Globalization;
		using System.IO;

		namespace WebApi.App_Code
		{
			public class LogUtil
			{
				public void WriteLog(string logModule, string message, string ErrorType)
				{
					try
					{
						string logFilePath = null;
						string EnableLog = null;
						//logFilePath = "C:\Logs_cmv\VentasOnLineLog_.txt"
						logFilePath = ConfigurationManager.AppSettings["LogFileNamePath"];
						//EnableLog = "1"
						EnableLog = ConfigurationManager.AppSettings["EnableLog"];
						//logFilePath = logFilePath.Replace(".txt", String.Format("{0}{1}{2}.txt", DateTime.Now.Day, DateTime.Now.Month, DateTime.Now.Year))
						logFilePath = logFilePath.Replace(".txt", string.Format("{0}.txt", DateTime.Now.ToString("ddMMyyyy")));
						if ((string.Compare(EnableLog, "1") == 0 & !string.IsNullOrEmpty(logFilePath)))
						{
							writeToLogFile(logFilePath, ErrorType + "," + logModule + "," + message);
						}
					}
					catch (Exception ex)
					{
						Console.WriteLine("Error escribiendo en archivo de LOG: " + ex.ToString());
						// // tratar de escribir al eventviewer
					}
				}
				private void writeToLogFile(string strLogFile, string logMessage)
				{
					string strLogMessage = null;
					StreamWriter swLog = default(StreamWriter);
					swLog = null;
					try
					{
						strLogMessage = string.Format("{0}: {1}", DateTime.Now.ToString("dd/MM/yyyy HH:mm:ss.fff", CultureInfo.InvariantCulture), logMessage);
						if ((!File.Exists(strLogFile)))
						{
							swLog = new StreamWriter(strLogFile);
						}
						else
						{
							swLog = File.AppendText(strLogFile);
						}
						swLog.WriteLine(strLogMessage);
						swLog.WriteLine();
					}
					catch (Exception ex)
					{
						Console.WriteLine("Error escribiendo en archivo de LOG: " + ex.ToString());
						//Trace.WriteLine(ex.ToString())
						// // tratar de escribir al eventviewer
					}
					finally
					{
						if (((swLog != null)))
						{
							swLog.Close();
							swLog.Dispose();
							swLog = null;
							strLogMessage = "";
						}
					}
				}
			}
		}