	public Email SendMailHtml(Email email)
			{          
				try
				{
					System.Net.Mail.MailMessage correo1 = new System.Net.Mail.MailMessage();
					correo1.From = new System.Net.Mail.MailAddress(Convert.ToString(ConfigurationManager.AppSettings["Mail"]));
					correo1.To.Add(email.Sender);
					correo1.CC.Add(email.Transmitter);
					correo1.Subject = email.Subject;
					correo1.Body = email.Body;               
					correo1.IsBodyHtml = true;
					correo1.Priority = System.Net.Mail.MailPriority.High;
					//Adjunta el Archivo a una Path especifico para luego ser enviado
					System.Net.Mail.SmtpClient smtp1 = new System.Net.Mail.SmtpClient();
					smtp1.Host = Convert.ToString(ConfigurationManager.AppSettings["ServerSMTP"]);
					smtp1.Port = Convert.ToInt32(ConfigurationManager.AppSettings["Port"]);

					smtp1.Credentials = new System.Net.NetworkCredential(Convert.ToString(ConfigurationManager.AppSettings["codigo"]), Convert.ToString(ConfigurationManager.AppSettings["clave"]));
					smtp1.Send(correo1);
					log.WriteLog("Proceso exitoso en SendMailHtml: ", "Proceso exitoso", "Info");
					email.Sent = true;
				}
				catch (Exception ex)
				{
					log.WriteLog("Error en SendMailHtml: " + ex.Message, "Error de Proceso", "Error");
					email.Sent = false;
				}
				return email;          
			}